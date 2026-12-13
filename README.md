# Türkçe sürüm hakkında

Bu depo, Android uygulamalarının medya oturumlarını ve MediaBrowserService kitaplıklarını başka bir uygulama üzerinden denemek için kullanılan **Google Media Controller Test** uygulamasının Türkçe arayüz ve Material 3 uyarlamalarını içerir. Medya uygulamalarının sunduğu oynatma kontrollerini, medya bilgilerini ve kitaplık gezinmesini test etmeye yardımcı olur.

## Kaynak proje

Bu çalışma, Google tarafından yayımlanan [googlesamples/android-media-controller](https://github.com/googlesamples/android-media-controller) deposundan fork edilmiştir. Özgün uygulamanın ve temel kodun telif hakkı Google'a aittir.

## Bu fork'un amacı

- Arayüzü Türkçe ve teknik bilgisi az kullanıcılar için daha anlaşılır hâle getirmek.
- Material 3 görünümüne doğru ilerlemek.
- [VIVI Music](https://github.com/search?q=VIVI+Music&type=repositories) gibi medya uygulamalarının dışarıya açtığı MediaSession kontrollerini ve MediaBrowser kitaplığını denemek.
- Özgün projenin medya test yeteneklerini korurken kullanım yönlendirmelerini iyileştirmek.

## Bu fork'ta yapılan değişiklikler

### Eklenenler

- Uygulama kartlarında durum etiketleri: “Şu an çalıyor” ve “Kitaplığı açık”.
- Uygulama kartına dokunarak medya denetim ekranını açma; test işlemini ayrı tutma.
- Medya denetimi sayfaları için Türkçe adlandırılmış sekmeler.
- Medya oynatma durumları ve desteklenmeyen kontroller için daha anlaşılır Türkçe açıklamalar.
- Hazırlama/çalma, arama, ses odağı ve test ekranlarına kısa kullanım yönlendirmeleri.
- Android Debug APK derlemesi için GitHub Actions iş akışı ve son başarılı ana dal derlemesi için sabit adlı Release APK çıktısı.

### Değiştirilenler

- Uygulama arayüzü ve test açıklamalarının Türkçeleştirilmesi.
- Material 3 teması, renkleri ve Material bileşenlerinin güncellenmesi.
- Test yapılandırma ve sonuç pencerelerinin daha okunabilir olacak şekilde düzenlenmesi.
- Uygulama listesi kartlarının seçim ve durum gösterimi davranışının iyileştirilmesi.
- Bildirim erişimi uyarısındaki eylem metninin “İzin ver” olarak açıklığa kavuşturulması.

### Düzeltilenler

- Kitaplık gezinmesinde yükleme hatasının boş liste gibi görünmesi; hata mesajı ve yeniden deneme davranışı eklendi.
- Android metin kaynaklarındaki biçimlendirme yer tutucusu hataları.
- Kotlin derleyici ve AndroidX bağımlılıkları arasındaki sürüm uyumsuzluğu.
- AppCompat menü geri çağrısı imza uyumsuzluğu.
- Test ekranlarındaki bazı metin kaynakları ve iletişim kutusu yerleşimi sorunları.

### Bilinenler ve sınırlamalar

- Bu depo bir müzik çalar değildir; seçilen medya uygulamasının MediaSession ve MediaBrowserService üzerinden sunduğu işlevleri test eder. Gösterilebilen kontroller ve kitaplık içeriği hedef uygulamanın desteğine bağlıdır.
- Arayüz ve Material 3 uyarlaması devam eden bir çalışmadır; tüm ekranların tamamen yeniden tasarlandığı iddia edilmemektedir.
- Yayınlanan APK şu anda Android'in varsayılan debug imzasıyla oluşturulur. GitHub Actions çalıştırıcıları arasında bu imza anahtarı kalıcı olarak paylaşılmadığından, farklı derlemeler aynı imzayı taşımayabilir. Böyle bir durumda yeni APK mevcut kurulumun üzerine güncelleme olarak yüklenmeyebilir; eski uygulamayı kaldırıp yenisini kurmak gerekebilir. Kalıcı güncelleme desteği için güvenli bir release imzalama anahtarı yapılandırılmalıdır.

## Korunan özellikler

Özgün projenin temel medya test işlevleri korunmuştur:

- MediaBrowserService sunan uygulamaları bulma ve bağlanma.
- Arama metni, medya kimliği, URI veya parametresiz şekilde prepare/play çağrıları gönderme.
- MediaSession oynatma durumunu ve medya üst verilerini izleme.
- Önceki/sonraki, oynat/duraklat, durdurma, sarma ve diğer desteklenen taşıma kontrollerini deneme.
- Uygulamanın sunduğu özel medya kontrollerini görüntüleme.
- Kitaplık ağacında gezinme ve medya arama.
- Ses odağı davranışını ve medya uygulamalarının test senaryolarını deneme.

## Lisans ve atıf

Bu proje, özgün Google projesinden türetilmiştir ve **Apache License 2.0** koşullarına tabidir. Özgün telif bildirimleri ve dosyalardaki lisans başlıkları korunmuştur. Bu fork'ta değişiklikler yapılmıştır; Google tarafından yayımlanmış veya desteklenen resmî bir Google ürünü değildir. Google adı yalnızca kaynak projeye atıf amacıyla kullanılır.

## APK'yı indir

[**En son APK'yı indir**](https://github.com/1kullanci-2/android-media-controller/releases/latest/download/media-controller-test.apk)

---

Media Controller Test
=====================
Create a simple MediaController that connects to a MediaBrowserService
in order to test inter-app media controls.
This tool is described in the Android documentation: [Using the media controller test app](https://developer.android.com/guide/topics/media-apps/audio-app/media-controller-test).

This app works with the Universal Android Music Player sample,
or any other app that implements the media APIs.
https://github.com/googlesamples/android-UniversalMusicPlayer


Usage
=====

1. Select an app from the list of those presented.
   * Only apps that register a service with an intent filter action of
   "android.media.browse.MediaBrowserService" will be shown.
2. Select the type of action to perform to start the player. Options are:
   * Search: Sends the text provided as a search via _prepareFromSearch()_ or
   _playFromSearch()_.
   * Media ID: Sends the text provided as a media ID via _prepareFromMediaId()_ or
   _playFromMediaId()_.
   * URI: Sends the text provided as a URI via _prepareFromUri()_ or
   _playFromUri()_.
   * No Input: Calls the methods _prepare()_ or _play()_ directly.
3. Text below the ```PREPARE``` and ```PLAY``` buttons updates based on changes to
   the media player state via _onPlaybackStateChanged_ and _onMetadataChanged_ and
   includes the current player state reported via _PlaybackStateCompat.getState()_.
4. Swipe to the left to see typical media controls with the media's art as a
   background, if provided.
5. Press ```back``` to return to the list of media apps.

Via ADB
-------

It's also possible to launch the app via ADB and the Activity manager (am).

Parameter | Extra Name
----------|-----------
Package name | `com.example.android.mediacontroller.PACKAGE_NAME`
Search term | `com.example.android.mediacontroller.SEARCH`
Media ID | `com.example.android.mediacontroller.MEDIA_ID`
URI | `com.example.android.mediacontroller.URI`

To start the app and connect to UAMP:

`adb shell am start -n com.example.android.mediacontroller/.LaunchActivity --es com.example.android.mediacontroller.PACKAGE_NAME "com.example.android.uamp"`

To perform a search with the term "jazz?" one would use:

`adb shell am start -n com.example.android.mediacontroller/.MediaAppControllerActivity --es com.example.android.mediacontroller.SEARCH "jazz?"`

Verification
============

Audio Focus
-----------

This app allows for testing how media apps respond to audio focus changes.

The app allows requesting and abandoning the following types of audio focus:

* AUDIOFOCUS_GAIN
* AUDIOFOCUS_GAIN_TRANSIENT
* AUDIOFOCUS_GAIN_TRANSIENT_MAY_DUCK

For more information on audio focus please see
[Managing Audio Focus](https://developer.android.com/guide/topics/media-apps/audio-focus.html).

Supported Actions
-----------------

This tool displays the supported actions as reported by the MediaSession in the call to
[MediaSessionCompat.setPlaybackState()](https://developer.android.com/reference/android/support/v4/media/session/MediaSessionCompat.html#setPlaybackState(android.support.v4.media.session.PlaybackStateCompat))
as a list of prepare and play actions on the main screen. For actions that are not declared as
supported, it also colors the buttons red on the controller screen.

See the screenshots below for examples.

Screenshots
===========

![](screenshots/screenshots.png "Controls, URIs, Playback")


License
=======

Copyright 2017 Google Inc. All rights reserved.

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.

