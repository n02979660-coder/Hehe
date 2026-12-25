name: Build APK
on: [push, workflow_dispatch]
permissions:
  contents: write
jobs:
  build:
    runs-on: ubuntu-24.04
    steps:
      - uses: actions/setup-java@v6
        with:
          distribution: temurin
          java-version: '17'
      - uses: gradle/actions/setup-gradle@v5
        with:
          gradle-version: '8.11.1'
          cache-disabled: true
      - name: Tulis proyek
        run: |
          J=app/src/main/java/id/flightradar/app
          A=app/src/main/assets
          mkdir -p $J $A app/src/main/res/drawable
          for f in leaflet.js leaflet.css; do
            curl -fsSL --retry 3 -o $A/$f https://cdnjs.cloudflare.com/ajax/libs/leaflet/1.9.4/$f
          done
          cat > settings.gradle <<'EOF'
          pluginManagement { repositories { google(); mavenCentral(); gradlePluginPortal() } }
          dependencyResolutionManagement { repositories { google(); mavenCentral() } }
          include ':app'
          EOF
          cat > app/build.gradle <<'EOF'
          plugins { id 'com.android.application' version '8.7.3' }
          android {
              namespace 'id.flightradar.app'
              compileSdk 34
              defaultConfig {
                  applicationId 'id.flightradar.app'
                  minSdk 24
                  targetSdk 34
                  versionCode 1
                  versionName '1.0'
              }
          }
          EOF
          cat > app/src/main/AndroidManifest.xml <<'EOF'
          <manifest xmlns:android="http://schemas.android.com/apk/res/android">
            <uses-permission android:name="android.permission.INTERNET"/>
            <uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION"/>
            <uses-permission android:name="android.permission.ACCESS_FINE_LOCATION"/>
            <application android:label="Flight Radar" android:icon="@drawable/ic"
                android:theme="@android:style/Theme.Material.Light.NoActionBar">
              <activity android:name=".MainActivity" android:exported="true"
                  android:configChanges="orientation|screenSize|screenLayout|smallestScreenSize|keyboardHidden|uiMode">
                <intent-filter>
                  <action android:name="android.intent.action.MAIN"/>
                  <category android:name="android.intent.category.LAUNCHER"/>
                </intent-filter>
              </activity>
            </application>
          </manifest>
          EOF
          cat > app/src/main/res/drawable/ic.xml <<'EOF'
          <vector xmlns:android="http://schemas.android.com/apk/res/android"
              android:width="48dp" android:height="48dp" android:viewportWidth="24" android:viewportHeight="24">
            <path android:fillColor="#14213D" android:pathData="M12,0a12,12 0,1 0,0.1 0z"/>
            <path android:fillColor="#FFB000" android:pathData="M19,15v-1.5l-6,-3.7V5.5a1,1 0,0 0,-2 0v4.3l-6,3.7V15l6,-1.8V17l-1.5,1.2V19.5L12,18.800l2.500,0.700V18.200L13,17v-3.800z"/>
          </vector>
          EOF
          cat > $J/MainActivity.java <<'EOF'
          package id.flightradar.app;

          import android.Manifest;
          import android.app.Activity;
          import android.content.Intent;
          import android.content.pm.PackageManager;
          import android.os.Bundle;
          import android.webkit.*;
          import java.io.*;
          import java.net.*;
          import java.util.Locale;
          import org.json.JSONObject;

          public class MainActivity extends Activity {
              private static final String UA = "FlightRadarPribadi/1.0 (__REPO__)";
              private WebView web;

              @Override
              protected void onCreate(Bundle state) {
                  super.onCreate(state);
                  web = new WebView(this);
                  setContentView(web);
                  WebSettings s = web.getSettings();
                  s.setJavaScriptEnabled(true);
                  s.setGeolocationEnabled(true);
                  s.setUserAgentString(s.getUserAgentString() + " " + UA);
                  web.addJavascriptInterface(this, "Android");
                  web.setWebViewClient(new WebViewClient() {
                      @Override
                      public boolean shouldOverrideUrlLoading(WebView v, WebResourceRequest r) {
                          try { startActivity(new Intent(Intent.ACTION_VIEW, r.getUrl())); }
                          catch (Exception ignored) { }
                          return true;
                      }
                  });
                  web.setWebChromeClient(new WebChromeClient() {
                      @Override
                      public void onGeolocationPermissionsShowPrompt(String o, GeolocationPermissions.Callback cb) {
                          cb.invoke(o, true, false);
                      }
                  });
                  try {
                      String html = asset("index.html")
                          .replace("/*LEAFLET_CSS*/", asset("leaflet.css"))
                          .replace("//LEAFLET_JS", asset("leaflet.js"));
                      web.loadDataWithBaseURL("https://flightradar.local/", html, "text/html", "utf-8", null);
                  } catch (IOException e) {
                      throw new RuntimeException(e);
                  }
              }

              private String asset(String name) throws IOException {
                  try (InputStream in = getAssets().open(name)) { return read(in); }
              }

              private static String read(InputStream in) throws IOException {
                  ByteArrayOutputStream out = new ByteArrayOutputStream();
                  byte[] buf = new byte[8192];
                  int n;
                  while ((n = in.read(buf)) != -1) out.write(buf, 0, n);
                  return out.toString("UTF-8");
              }

              private static String get(String url) throws IOException {
                  HttpURLConnection c = (HttpURLConnection) new URL(url).openConnection();
                  c.setConnectTimeout(8000);
                  c.setReadTimeout(8000);
                  c.setRequestProperty("User-Agent", UA);
                  try {
                      if (c.getResponseCode() != 200) throw new IOException("HTTP " + c.getResponseCode());
                      try (InputStream in = c.getInputStream()) { return read(in); }
                  } finally {
                      c.disconnect();
                  }
              }

              private void js(final String code) {
                  runOnUiThread(() -> { if (!isDestroyed()) web.evaluateJavascript(code, null); });
              }

              @JavascriptInterface
              public void load(double lat, double lon, int nm) {
                  // Locale.US: locale Indonesia memakai koma desimal
                  String la = String.format(Locale.US, "%.4f", lat);
                  String lo = String.format(Locale.US, "%.4f", lon);
                  new Thread(() -> {
                      String[] urls = {
                          "https://api.airplanes.live/v2/point/" + la + "/" + lo + "/" + nm,
                          "https://api.adsb.lol/v2/lat/" + la + "/lon/" + lo + "/dist/" + nm
                      };
                      String error = "";
                      for (String u : urls) {
                          try {
                              js("onData(" + JSONObject.quote(get(u)) + ")");
                              return;
                          } catch (Exception e) {
                              error = String.valueOf(e.getMessage());
                          }
                      }
                      js("onFail(" + JSONObject.quote(error) + ")");
                  }).start();
              }

              @JavascriptInterface
              public void locate() {
                  runOnUiThread(() -> {
                      if (checkSelfPermission(Manifest.permission.ACCESS_COARSE_LOCATION)
                              == PackageManager.PERMISSION_GRANTED) js("doLocate()");
                      else requestPermissions(new String[]{
                          Manifest.permission.ACCESS_FINE_LOCATION,
                          Manifest.permission.ACCESS_COARSE_LOCATION}, 1);
                  });
              }

              @Override
              public void onRequestPermissionsResult(int code, String[] perms, int[] results) {
                  for (int r : results) {
                      if (r == PackageManager.PERMISSION_GRANTED) { js("doLocate()"); return; }
                  }
                  js("note('Izin lokasi ditolak')");
              }

              @Override
              protected void onPause() { web.onPause(); web.pauseTimers(); super.onPause(); }

              @Override
              protected void onResume() { super.onResume(); web.onResume(); web.resumeTimers(); }

              @Override
              protected void onDestroy() { web.destroy(); super.onDestroy(); }
          }
          EOF
          sed -i "s#__REPO__#$GITHUB_REPOSITORY#" $J/MainActivity.java
          cat > $A/index.html <<'EOF'
          <!doctype html>
          <meta charset="utf-8">
          <meta name="viewport" content="width=device-width,initial-scale=1,user-scalable=no">
          <style>/*LEAFLET_CSS*/</style>
          <style>
          html,body{margin:0;height:100%;font-family:sans-serif;color:#14213d}
          #map,#bar,#card{position:absolute;left:0;right:0}
          #map{top:0;bottom:0}
          #bar,#card{z-index:1000;margin:10px;border-radius:12px;padding:12px 14px}
          #bar{top:0;background:#14213d;color:#fff;display:flex;gap:10px;align-items:center;justify-content:space-between}
          button{background:#ffb000;color:#14213d;border:0;border-radius:8px;padding:10px;font-weight:bold}
          #card{display:none;bottom:16px;background:#fff;border-top:5px solid #ffb000;box-shadow:0 2px 12px #0005}
          #card b{font-size:22px}
          #card div{display:flex;justify-content:space-between;gap:12px;padding-top:6px}
          </style>
          <div id="map"></div>
          <div id="bar"><span id="st">Memuat pesawat...</span><button onclick="Android.locate()">Lokasi saya</button></div>
          <div id="card"></div>
          <script>//LEAFLET_JS
          </script>
          <script>
          var map = L.map('map', {zoomControl: false, worldCopyJump: true}).setView([-6.2, 106.8], 8);
          L.tileLayer('https://tile.openstreetmap.org/{z}/{x}/{y}.png', {
            maxZoom: 19,
            referrerPolicy: 'strict-origin-when-cross-origin',
            attribution: '© <a href="https://www.openstreetmap.org/copyright">OpenStreetMap</a> contributors | airplanes.live, adsb.lol'
          }).addTo(map);
          var me = L.circleMarker([0, 0], {radius: 8, color: '#fff', fillColor: '#2563eb', fillOpacity: 1});
          var data = {}, marks = {}, sel = null, busy = false, again = false, last = 0, timer;
          function $(id) { return document.getElementById(id); }
          function note(t) { $('st').textContent = t; }
          function esc(t) { return String(t).replace(/&/g, '&amp;').replace(/</g, '&lt;'); }
          function num(x, mul, unit) {
            return typeof x === 'number' ? Math.round(x * mul).toLocaleString('id-ID') + ' ' + unit : '-';
          }
          function icon(a) {
            var deg = Number(a.track || a.true_heading) || 0;
            return L.divIcon({className: '', iconSize: [34, 34], iconAnchor: [17, 17],
              html: '<svg viewBox="0 0 24 24" width="34" height="34" style="transform:rotate(' + deg + 'deg)">' +
                '<path fill="' + (a.hex === sel ? '#d7263d' : '#ffb000') + '" stroke="#14213d" ' +
                'd="M21 16v-2l-8-5V3.500a1.500 1.500 0 0 0-3 0V9l-8 5v2l8-2.500V19l-2 1.500V22l3.500-1 3.500 1v-1.500L13 19v-5.500z"/></svg>'});
          }
          function card() {
            var a = data[sel], c = $('card');
            c.style.display = a ? 'block' : 'none';
            if (!a) return;
            var rows = [
              ['Registrasi', a.r || '-'],
              ['Tipe', a.desc || a.t || '-'],
              ['Ketinggian', a.alt_baro === 'ground' ? 'Di darat' : num(a.alt_baro, 0.3048, 'm')],
              ['Kecepatan', num(a.gs, 1.852, 'km/jam')],
              ['Arah', num(a.track, 1, 'derajat')],
              ['Naik/turun', num(a.baro_rate, 0.3048, 'm/menit')],
              ['Squawk', a.squawk || '-']
            ];
            c.innerHTML = '<b>' + esc((a.flight || '').trim() || a.r || a.hex) + '</b>' +
              rows.map(function (r) { return '<div><span>' + r[0] + '</span><strong>' + esc(r[1]) + '</strong></div>'; }).join('');
          }
          function draw() {
            var view = map.getBounds().pad(0.2), seen = {}, n = 0;
            Object.keys(data).forEach(function (h) {
              var a = data[h], p = [a.lat, a.lon];
              if (n >= 500 || !view.contains(p)) return;
              n++; seen[h] = true;
              if (marks[h]) marks[h].setLatLng(p).setIcon(icon(a));
              else marks[h] = L.marker(p, {icon: icon(a)}).addTo(map).on('click', function () { sel = h; draw(); });
            });
            Object.keys(marks).forEach(function (h) {
              if (!seen[h]) { map.removeLayer(marks[h]); delete marks[h]; }
            });
            card();
          }
          function later(ms) { clearTimeout(timer); timer = setTimeout(refresh, ms); }
          function refresh() {
            var now = Date.now();
            if (busy && now - last < 40000) return;
            if (now - last < 2000) { later(2000); return; }
            busy = true; again = false; last = now;
            var c = map.getCenter().wrap();
            var nm = Math.ceil(map.distance(map.getCenter(), map.getBounds().getNorthEast()) / 1852);
            Android.load(c.lat, c.lng, Math.max(5, Math.min(250, nm)));
          }
          function done() { busy = false; if (again) later(700); }
          function onData(text) {
            done();
            var list;
            try { list = JSON.parse(text).ac || []; } catch (e) { note('Data rusak, mencoba lagi'); return; }
            data = {};
            list.forEach(function (a) {
              if (typeof a.lat === 'number' && typeof a.lon === 'number' && !(a.seen_pos > 60)) data[a.hex] = a;
            });
            draw();
            var n = Object.keys(data).length;
            note(n ? n + ' pesawat, ' + new Date().toLocaleTimeString('id-ID') : 'Belum ada pesawat terdeteksi di area ini');
          }
          function onFail(msg) { done(); note('Gagal ambil data: ' + msg); }
          function doLocate() {
            note('Mencari lokasi...');
            navigator.geolocation.getCurrentPosition(function (p) {
              var ll = [p.coords.latitude, p.coords.longitude];
              me.setLatLng(ll).addTo(map);
              map.setView(ll, 9);
              later(700);
            }, function () { note('Lokasi gagal. Nyalakan GPS.'); }, {timeout: 15000, maximumAge: 60000});
          }
          map.on('click', function () { sel = null; draw(); });
          map.on('moveend', function () { draw(); if (busy) again = true; else later(700); });
          refresh();
          setInterval(refresh, 10000);
          </script>
          EOF
      - name: Build
        run: gradle assembleDebug --no-daemon
      - name: Terbitkan APK
        env:
          GH_TOKEN: ${{ github.token }}
        run: |
          cp app/build/outputs/apk/debug/app-debug.apk FlightRadar.apk
          gh release create "v$GITHUB_RUN_NUMBER" FlightRadar.apk --repo "$GITHUB_REPOSITORY" \
            --target "$GITHUB_SHA" --title "Flight Radar v$GITHUB_RUN_NUMBER" --notes "Unduh FlightRadar.apk"
