<div align="center">

<h1>tvOS Launcher Ecosystem Apps for Android TV</h1>

<p><strong>⚠️ Compatibility note:</strong> Some apps in this ecosystem only work with the companion tvOS Launcher installed.</p>

<p><strong>A collection of Android TV apps designed for the big screen, the remote, and everyday use.</strong></p>

<p>
  A central release hub for apps in the tvOS Launcher ecosystem:
  Apple Music, Apple Photo, AirPlay, Files, and more.
</p>

<p>
  <strong>tvOS-inspired design</strong>
  &nbsp;·&nbsp;
  <strong>D-pad-first navigation</strong>
  &nbsp;·&nbsp;
  <strong>Smooth performance</strong>
  &nbsp;·&nbsp;
  <strong>One ecosystem</strong>
</p>

</div>

<hr>

<h2>About this repository</h2>

<p>
  This repository brings together release downloads and information for current and future
  Android TV apps in the tvOS Launcher ecosystem. Each app may have its own source repository,
  package name, version history, and release schedule.
</p>

<p>
  The goal is to make it easy to find the right APK, understand what changed in each release,
  and verify a download when a checksum is provided.
</p>

<h2>Our design principles</h2>

<h3>A familiar, cinematic TV experience</h3>

<p>
  The apps take inspiration from the clarity and presentation of tvOS: spacious layouts,
  prominent content, layered surfaces, and focused interactions. Each app has its own identity
  and implementation.
</p>

<h3>Designed for the D-pad</h3>

<p>A TV remote is the primary way to move through the interface. Apps aim to provide:</p>

<ul>
  <li>Predictable movement between controls and content</li>
  <li>Clear focus indicators that are easy to see from across the room</li>
  <li>Useful Back and Select behavior</li>
  <li>Remote-friendly menus, settings, and dialogs</li>
  <li>Minimal reliance on touch input or a phone keyboard</li>
</ul>

<h3>Smooth and responsive</h3>

<p>
  The ecosystem aims to keep everyday interactions fluid and responsive, with attention to
  startup time, navigation, scrolling, memory use, and graphics performance. Loading states
  should remain clear when content depends on a network connection.
</p>

<p>
  Performance and compatibility can vary depending on the TV model, Android version,
  network connection, and features used by each app.
</p>

<h2>Apps</h2>

<table>
  <thead>
    <tr>
      <th align="left">App</th>
      <th align="left">Purpose</th>
      <th align="left">Where to find it</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Apple Music</strong></td>
      <td>Listen to and browse music on Android TV with a large-screen, remote-friendly experience.</td>
      <td>Check Releases for available versions.</td>
    </tr>
    <tr>
      <td><strong>Apple Photo</strong></td>
      <td>Browse photos and albums on your TV through the Apple Photo companion app.</td>
      <td>Check Releases for available versions.</td>
    </tr>
    <tr>
      <td><strong>AirPlay</strong></td>
      <td>Receive compatible audio, video, or screen content from Apple devices on Android TV.</td>
      <td>Check Releases for available versions.</td>
    </tr>
    <tr>
      <td><strong>Files</strong></td>
      <td>Browse files on the TV and manage supported downloads and app packages.</td>
      <td>Check Releases for available versions.</td>
    </tr>
    <tr>
      <td><strong>More apps</strong></td>
      <td>Additional apps may join the ecosystem over time.</td>
      <td>Check this page for new releases.</td>
    </tr>
  </tbody>
</table>

<p>
  App availability, features, Android requirements, and device compatibility may differ
  between releases. Read the notes for the specific app and version before installing.
</p>

<h2>Download an app</h2>

<ol>
  <li>Open the <strong>Releases</strong> section of this repository.</li>
  <li>Find the release for the app you want.</li>
  <li>Review the version, release notes, Android requirements, and device details.</li>
  <li>Download the APK asset for that app.</li>
  <li>If a SHA-256 checksum is provided, verify the downloaded file before installing it.</li>
</ol>

<p>
  APKs are distributed through GitHub Releases. A release may also include checksums,
  update metadata, or additional installation notes.
</p>

<h2>Install an APK</h2>

<p>
  Android TV may ask you to allow installation from the app you use to open the downloaded APK.
  Follow the on-screen instructions on your device.
</p>

<p>You can also install an APK with ADB from a computer connected to the TV:</p>

<pre><code>adb install -r AppName-v1.0.0.apk</code></pre>

<p>
  Replace the example filename with the APK you downloaded. The app’s release notes may include
  additional installation instructions.
</p>

<h2>App identity and updates</h2>

<p>
  Android identifies an installed app by its package name. The package name determines which app
  an APK installs or updates; the filename is only a label for people browsing downloads.
</p>

<p>
  To install an update over an existing app, the APK must use the same package name and a
  compatible signing key. Android will reject an update if the APK belongs to another package
  or uses an incompatible key.
</p>

<p>
  Where machine-readable update metadata is published, it can map each app’s stable ID and
  Android package name to its version, release asset, and checksum. This helps a launcher or
  companion app find the correct APK without relying on the filename alone.
</p>

<h2>Release information</h2>

<p>Release pages may include:</p>

<ul>
  <li>App name and version</li>
  <li>A summary of new features, improvements, and fixes</li>
  <li>Supported Android versions or device requirements</li>
  <li>The APK download</li>
  <li>A SHA-256 checksum</li>
  <li>Update metadata, when available</li>
  <li>Links to the corresponding source code and license information</li>
</ul>

<p>
  Each app has its own version history. Release assets should be named clearly so users can
  identify the app and version they are downloading.
</p>

<h2>Verify a download</h2>

<p>
  When a release includes a SHA-256 checksum, calculate the hash of the downloaded APK and
  compare it with the value published for that release.
</p>

<p><strong>macOS or Linux:</strong></p>

<pre><code>shasum -a 256 AppName-v1.0.0.apk</code></pre>

<p><strong>Windows PowerShell:</strong></p>

<pre><code>Get-FileHash .\AppName-v1.0.0.apk -Algorithm SHA256</code></pre>

<p>
  The calculated hash should match the checksum published with that release. A checksum can
  help detect a damaged or changed download; it does not by itself verify who created the APK.
</p>

<h2>Source code, references, and licenses</h2>

<p>
  This is a release repository. Source code may be maintained in separate repositories for
  each app. The projects and documentation below are provided as technical references and
  further reading. Being listed here does not, by itself, mean that their code is included
  in an app.
</p>

<h3>AirPlay references</h3>

<ul>
  <li><a href="https://github.com/ebreen/shield-airplay">Shield AirPlay</a></li>
  <li><a href="https://github.com/jqssun/android-airplay-server">android-airplay-server</a></li>
  <li><a href="https://github.com/FDH2/UxPlay">UxPlay</a></li>
  <li><a href="https://ffmpeg.org/">FFmpeg</a></li>
  <li><a href="https://github.com/libimobiledevice/libplist">libplist</a></li>
  <li><a href="https://github.com/anilbeesetti/nextplayer">Next Player</a></li>
</ul>

<h3>Apple Music references</h3>

<ul>
  <li><a href="https://github.com/megarohas/apple-music-android-tv">AMTV — Apple Music for Android TV</a></li>
  <li><a href="https://github.com/JObersi10/apple-music-tv">Apple Music TV</a></li>
  <li><a href="https://developer.apple.com/documentation/musickitjs">Apple MusicKit JS documentation</a></li>
</ul>

<h3>Photo references</h3>

<ul>
  <li><a href="https://github.com/giejay/Immich-Android-TV">Immich Android TV</a></li>
  <li><a href="https://developer.android.com/training/data-storage/shared/photopicker">Android Photo Picker documentation</a></li>
</ul>

<h3>Files references</h3>

<ul>
  <li><a href="https://github.com/wishissue/wishifiles">WishiFiles</a></li>
  <li><a href="https://developer.android.com/guide/topics/providers/document-provider">Android Storage Access Framework documentation</a></li>
</ul>

<p>
  License terms can differ between apps and included components. Review the source repository,
  license files, and notices for the specific app before redistributing its APK or source code.
</p>

<h2>Compatibility</h2>

<p>
  The apps are intended for Android TV and Google TV devices, but minimum Android versions
  and supported features may vary by app.
</p>

<p>
  A device’s processor, available memory, Android version, remote control, network connection,
  and installed system components may affect how an app behaves. Check the release notes for
  known limitations and requirements.
</p>

<h2>Feedback and support</h2>

<p>If you need help with an app:</p>

<ol>
  <li>Check the release notes and the app’s documentation.</li>
  <li>Confirm that the APK is intended for your app and device.</li>
  <li>If a source repository is linked, report the issue there.</li>
  <li>Include the app version, Android version, TV model, and steps to reproduce the issue.</li>
</ol>

<p>
  Do not include passwords, Apple ID details, access tokens, or other private information
  in a public issue.
</p>

<h2>Trademarks and affiliation</h2>

<p>
  Apple, Apple Music, AirPlay, and related names and marks belong to their respective owners.
  Product names are used only to describe compatibility and functionality.
</p>

<p>
  This is an independent project. It is not affiliated with, sponsored by, or endorsed by
  Apple Inc.
</p>

<hr>

<div align="center">
  <p><em>Made for Android TV. Designed for the remote.</em></p>
</div>
