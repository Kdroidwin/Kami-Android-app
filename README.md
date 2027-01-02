# Kami-Android-app
おすすめ　アプリ集
- [ブログ](https://kdroidwin.hatenablog.com/) 
- [Codebergリポジトリ](https://codeberg.org/Kdroidwin/Kami-Android-app) - バックアップ
- [予備のGitFlicリポジトリ](https://gitflic.ru/project/kdroidwin/kami-android-app) - バックアップ
- [予備のGithubリポジトリ](https://github.com/Kdroidwin/Kami-Android-app) - バックアップ
- これも追加すべきアプリがあったら教えてください。
- [Twitter](https://x.com/Kdroidwin1)

- ⭐️⭐️超おすすめ
- ⭐️　 おすすめ（実用性が高い）
- `Proprietary`       
開発元が独占的に所有・管理しているソフトウェアや技術
ソースコードは公開されず、改変・再配布に制限がある。
プロプライエタリだから危険、オープンソースだから安全というわけではないです。

- `TD`   
トラスト前提（trust-based distribution）
主に第三者がビルド同一性を検証できない配布モデルにこのマークが付けられる。
このマークがない場合F-Droidでインストールできることが多い。このマークがあれば100%危険というわけではないです。

- 🔍
クライアント側の第三者監査あり
Proton系、Bitwarden、Mullvad VPN　など


- ⚰️
開発終了/2年以上更新していない

- ⚠️
プライバシーに少し問題があるアプリ

これらのマークはつけ忘れの恐れがあるのでissueやPullRequestしていただけると幸いです。

# ガイド
- 基本的にAccrescentからインストールしてください。
- もちろんF-Droidにも基盤システムが古いことや更新が遅く脆弱性対応に遅れが出てしまうこと、古いアプリやセキュリティ上の問題があるアプリが放置されていること、古いAndroid APIを対象にしている問題などがあり完璧ではありません。
- F-Droidに掲載されていること自体が安全性の保証にはならないです。
- AccrescentはF-Droidとは異なり、ストア側がビルドや署名をやり直しません。Accrescentはアプリの配布元が改ざん(第三者による攻撃等)されても、開発者が署名した正規アプリであることを検証できる仕組みがある。
- Obtainiumやそのフォークを使う際もプライバシーやマルウェアリスク（セキュリティのことは考えない）のことを考えるならF-Droidをソースにするべきことを覚えておいてください。[参照](https://x.com/Kdroidwin1/status/2037463883263479944?s=20)
- IzzyOnDroidではマルウェアアプリが一時的に配布されていたケースがあるので注意してください。
- 公式ストアやGitHubでも検証されていないアプリには注意してください。
- GooglePlayストアではなくAuroraStoreを使ってトラッカーや権限などを確認してください。Exodus Privacyを利用したトラッカーの確認ができます。ただし、Aurora Storeが取得したAPKの署名者が正規の開発者であることや確実にGooglePlayからAPKを取得していることまで保証するわけではありません。
- Shizukuを使えばADB/ワイヤレスデバッグでシステムAPIを使えるようにできObtainiumやAuroraStoreからのインストールは半自動になります。ShizukuからADB権限を安易に沢山のアプリに与えないことも重要です。
- [AppVerifier](https://github.com/soupslurpr/AppVerifier)を使えばAPKの署名（サイン）をチェックして、改ざんされてないか確認することができる。

- 通信の解析・記録をしたいならPCAPdroidをおすすめします。既知のトラッカー確認ならTrackerControlもありです。AndroidのVPN機能を利用するため、通常は他のVPNアプリと同時利用できません。
- FLOSSアプリの割合を確認したいなら[Librefind](https://f-droid.org/packages/com.jksalcedo.librefind/)を使うと良い。FLOSSであることとセキュリティが高いことは別です。
- 安易に改変(mod)されたアプリをインストールしないこと
- Google検索結果に表示されたMOD APK配布サイトからのインストールは、提供元やファイルの完全性を確認できない場合が多く、マルウェアが含まれている可能性もあるため、避けたほうが安全です。どうしても利用する場合は、利用者の実績や検証情報が比較的確認しやすいMobilismなどのコミュニティを選ぶほうが、無名の配布サイトよりはリスクを抑えられると思います。ただし、Mobilismであっても安全性が保証されるわけではないです。
- これらのアプリを入れる際は自己責任です。開発者が信頼できるかどうかは各自で評価してください。


# チュートリアル
- ObtainiumかそのフォークとAurorastoreをインストール
- Shizuku-nextを導入
- IronFoxやTitaniumを導入
- Mixplorerなどのファイラーアプリを導入




## 目次
- [OS](#OS)
- [動画](#動画)
- [ファイル関連](#ファイル関連)
- [音楽](#音楽)
- [ブラウザ](#ブラウザ)
- [5ch](#5ch)
- [SNS](#sns)
- [SMS](#sms)
- [メール](#メール)
- [本](#本)
- [カメラ関連](#カメラ関連)
- [画像関連](#画像関連)
- [APK関連](#apk関連)
- [アプリストア/ アプリ更新](#アプリストア-アプリ更新)
- [インストーラー](#インストーラー)
- [自動化](#自動化)
- [キーボード/ ボタンマッパー](#キーボード-ボタンマッパー)
- [ランチャー関連](#ランチャー関連)
- [システム](#システム)
- [AI](#ai)
- [カレンダー](#カレンダー)
- [天気](#天気)
- [電卓](#電卓)
- [時計](#時計)
- [PDF](#pdf)
- [メモ、記録](#メモ記録)
- [バッテリー](#バッテリー)
- [録音](#録音)
- [ポイント/ウォレット](#ポイント/ウォレット)
- [翻訳](#翻訳)
- [交通](#交通)
- [学習](#学習)
- [マップ関連](#マップ関連)
- [セキュリティ](#セキュリティ)
- [通信](#通信)
- [エミュレーター](#エミュレーター)
- [ゲームエミュレーター](#ゲームエミュレーター)
- [PCゲーム / ノベルゲーム系](#pcゲーム--ノベルゲーム系)
- [ゲーム関連ツール](#ゲーム関連ツール)
- [その他ゲーム](#その他ゲーム)
- [非推奨](#非推奨)


## OS
アプリではないが、単独で紹介するのも憚られたためここで紹介

- [GrapheneOS](https://grapheneos.org/)⭐️⭐️ - セキュリティとプライバシーを重視したAndroidベースのOS。アプリごとのネットワーク・センサー・ストレージ・連絡先権限を細かく制御でき、Google Playも通常のアプリと同じサンドボックス内で利用可能。強化されたメモリ保護、自動再起動、Verified Bootやブートローダーの再ロックなどにも対応。
- [iodéOS](https://iode.tech/iodeos/) - LineageOSをベースにした、広告・トラッカー対策重視のAndroid ROM。アプリごとの通信先を監視・遮断できるファイアウォールを搭載し、microGにも対応。Googleサービスへの依存を減らしながら、Pixel、Fairphone、Samsung、Xiaomiなど幅広い端末で利用できる。
- [LineageOS](https://lineageos.org/) - AndroidをベースにしたオープンソースのカスタムOS。メーカー製アプリなどを減らした軽量でクリーンなAndroidを使え、古い端末にも新しいAndroidやセキュリティアップデートを提供。
- [CalyxOS](https://calyxos.org/)⭐️ - プライバシーを重視したAndroidベースのオープンソースOS。オプションのmicroGを利用でき、Google Play依存を減らしつつ普段使いしやすい構成。Verified Bootやブートローダーの再ロックにも対応。The Fairphone (Gen. 6)、SHIFTphone 8、Fairphone 5、Moto G84 5Gを持っている方向け。
- [crDroid](https://crdroid.net/)⭐️- LineageOSベースの機能豊富でカスタマイズ性が高いROM。ステータスバー、クイック設定、ロック画面、ナビゲーションなどの詳細な調整が可能で、ゲームモードやスマート充電などの実用的機能も搭載。 
- [Evolution X](https://evolution-x.org/) - Google PixelのUIをベースに、強力なカスタマイズ機能を盛り込んだROM。Pixelのような洗練された外見を維持しつつ、テーマやジェスチャー、システム動作などを詳細に自分好みに変更できる。 
- [Paranoid Android](https://paranoidandroid.io/) - 独自機能と洗練されたUIカスタマイズに定評があるROM。安定性を維持しつつ、標準のAndroidにはない便利な機能や見た目の変更オプションを提供。 



## 動画

- [YouTube Morphe](https://morphe.software/) ⭐️ `TD`- YouTube Revancedの元貢献者が作成した新たなYouTube非公式アプリ。安定している。広告なし、バックグラウンド再生、PiP、SponsorBlock機能など。非rootユーザーは [microG GmsCore](https://github.com/MorpheApp/MicroG-RE/) のインストールが必須。
- [NewTube](https://github.com/aleixrodriala/newtube) `TD`- SmartTubeをベースにした非公式のAndroid向けYouTubeクライアント。UIが公式YouTubeアプリとよく似ている。スマホ・タブレット向けの操作画面に、バックグラウンド再生、ミニプレーヤー、ピクチャーインピクチャー、動画のオフライン保存などを追加。
- [PipePipe](https://github.com/InfinityLoop1308/PipePipe)⭐️⭐️ - NewPipe のフォーク。アカウントなしでYouTubeやニコニコ、Bilibiliなどが見れる。SponsorBlock機能あり。
- [nicoid Re](https://github.com/chikuwadon/nicoid-re-patches) `TD` -  現在のニコニコ動画の仕様に対応させたnicoid動画プレイヤー
- [Tubular Revived](https://github.com/feuerswut/Tubular-Revived) - NewPipe フォーク。SponsorBlock と RYD 対応。
- [StanDroid](https://github.com/kusamaru/StanDroid)`TD` - たちみどろいどのフォーク。ニコニコ動画を快適に見れるアプリ。広告ブロック機能、バックグラウンド再生。
- [Stremio](https://github.com/stremio-native/stremio-android) `TD`- メディアプレーヤー。アドオン経由でストリーミング再生ができる。アドオン追加推奨。Stremioのコア/Addonエコシステムを利用してUIと再生部分を作り直した非公式OSSクライアント
- [NuvioMobile](https://github.com/NuvioMedia/NuvioMobile) `TD`-映画・ドラマなどの動画をスマホやタブレットで見る。Stremioアドオン対応 NuvioMobile Enhancedというフォークもある。
- [Debrify](https://github.com/varunsalian/debrify) `TD`- 各種ストリーミングサービス、WebDAV、IPTV、Stremioアドオン、YouTubeなどを一つにまとめて視聴できるクロスプラットフォームのメディアハブ。Real-Debrid、Torbox、Premiumizeなどにも対応し、字幕・再生位置同期・Trakt/Simkl連携も可能
> [!NOTE]
> StremioやNuvio関連のアプリを利用するときは、VPNを使いましょう。開示請求のリスクがあります。
- [Animiru](https://github.com/Quickdesh/Animiru)⭐️`TD` - Aniyomi のフォーク。漫画機能をカットしてUIを改善したもの。Jellyfin も使える。myanimelist等のトラッカーも使用可能。
- [yuzuno/anime-extensions](https://github.com/yuzono/anime-extensions) `TD` Aniyomi,Animiru向けの拡張機能
- [Secozzi/anime-extensions](https://github.com/Secozzi/aniyomi-extensions) `TD` Aniyomi向けのJellyfin&TorBox&Stremio拡張機能
- [Zangetsu](https://github.com/Spyou/Zangetsu) `TD` - アニメ、映画、ドラマ、漫画、ライトノベルをまとめて管理・視聴できる。作品の検索・視聴・読書、進捗や視聴履歴の管理、AniListなどとの同期が可能。コンテンツごとにソースやプレイヤー・リーダーを切り替えられ、Android TV向けのリモコン操作にも対応

- [M3UAndroid](https://github.com/oxyroid/M3UAndroid)`TD` ⭐️- IPTVプレイヤー。M3Uプレイリストを使って世界中のTV番組を再生可能。  
  - [世界中の番組](https://iptv-org.github.io/iptv/index.m3u)  
  - [日本のみ](https://iptv-org.github.io/iptv/countries/jp.m3u)
- [VLC media player](https://nightlies.videolan.org/) - オープンソース。ほとんどの動画拡張子に対応している。画面に合わせてフィットできる。GooglePlay版は更新が遅いので非推奨。
- [mpvKt](https://github.com/abdallahmehiz/mpvKt) ⚰️ - mpv-android をベースにし、Jetpack Compose で構築された Android 用メディアプレーヤー。VLCよりカスタマイズ豊富。
- [mpvRx](https://github.com/Riteshp2001/mpvRx) `TD`- mpv-android をベースにした多機能メディアプレーヤー。ファイル管理もできる。
- [Nextplayer](https://github.com/anilbeesetti/nextplayer) - シンプルなメディアプレーヤー。UIがかなり良い。
- [Xtra](https://github.com/crackededed/Xtra) - Twitchクライアント。広告なし、オープンソース。動画をダウンロードできる。
- [PurpleTV](https://purpletv.notion.site/Official-PurpleTV-Wiki-3d8d931ade15493dbb3dfe0ce0f6a5cc) `Proprietary,TD` - 旧TwitchMOD。公式TwitchのUIと同じ。

## ダウンロード関連

- [1DM](https://play.google.com/store/apps/details?id=idm.internet.download.manager) ⚠️⭐️`Proprietary,TD`- ダウンロードアプリ。YouTubeや有料サブスクを除く多くの動画サイトから動画をダウンロードや画像等ファイル抽出できる。torrentや画像、字幕ファイルなども対応。  
  有料版は広告非表示やテーマ変更が可能。
- [SuperX Video Downloader](https://github.com/alexch33/super-video-downloader) - FLOSSがいいならこちら。
- [LibreTorrent](https://github.com/proninyaroslav/libretorrent) - torrentクライアント。OSS。Material You、Android 15対応。
> [!NOTE]
> LibreTorrent関連のアプリを利用するときは、VPNを使いましょう。開示請求のリスクがあります。
- [qBittorrent-Manager](https://github.com/Yash-Garg/qBittorrent-Manager) - qBittorrent(PCソフト)向けのリモートサーバー管理アプリ。導入難易度はそこそこ高い。
- [Unchained](https://github.com/LivingWithHippos/unchained-android) - Real Debrid と連携し、ホスティングサービスなどからダウンロード。
- [Nyanpasu-next](https://github.com/Kdroidwin/Nyanpasu-next)`TD` - nyaa のアプリ。トラッカー機能あり。Android13以上対応、機能追加したNyanpasuのフォーク
- [Torrent Search ](https://github.com/prajwalch/TorrentSearch) - 複数のトラッカーサイトからトレントを検索
- [KensakuDL](https://github.com/hashierholmes/KensakuDL)`TD` - アニメを検索して複数話をまとめてダウンロードし、オフラインで再生できるAndroidアプリ。アプリ内プレーヤーとダウンロードキューを備える。外部サービスから配信元を取得する。
- [YTDLnis](https://github.com/deniscerri/ytdlnis) - yt-dlp のGUI版。動画ダウンローダー。SealPlusよりダウンロード設定が豊富。SponsorBlock対応。
- [piko](https://github.com/NihilDigit/piko) `TD`- pikpakの非公式クライアント。torrentサイトのマグネットリンクからアップロードなしでダウンロード可能(無料プランでは6GBまで)。フォルダごとのダウンロードや複数アカウントも対応。TorBoxを試すことも推奨

## ファイル関連

- [Nextcloud](https://apps.nextcloud.com/apps/android_nextcloud_app) - オープンソースのクラウドストレージおよびファイル共有プラットフォーム。自分のサーバーにインストールして使える。NASを使う手もある。
- [MiXplorer](https://www.apkmirror.com/apk/hootan-parsa/mixplorer-hootanparsa/)⭐️⭐️`Proprietary,TD` - 圧縮解凍、FTP、SMB、HTTPサーバー、nomedia作成、無限タブ、クラウドストレージ、USB OTG対応など、非常に高機能なファイラー。
- [MiXplorer Beta](https://www.apkmirror.com/apk/hootan-parsa/mixplorer-beta/)⭐️⭐️`Proprietary,TD` - MiXplorer の beta版。
- [MixArchive](https://www.apkmirror.com/apk/hootan-parsa/mix-archive/)`Proprietary,TD` - MiXplorer でzipファイル等を開くアドオン。
- [MixTagger](https://www.apkmirror.com/apk/hootan-parsa/mix-tagger/) `Proprietary,TD`- 動画や音楽にタグ付けできるアドオン。
- [SD Maid SE](https://github.com/d4rken-org/sdmaid-se) `TD`- 不要なデータやゴミファイルを見つけて削除し、キャッシュや残存ファイルを整理するシステムクリーナー。
- [FilePipe](https://github.com/bikram-agarwal/FilePipe) -ファイルを自動整理

> [!NOTE]
> **セキュリティ・プライバシー重視のクラウドストレージ**
>
> **Proton Drive** — プライバシーと使いやすさのバランス重視。無料プランでもエンドツーエンド暗号化に対応しています。
>
> **Tresorit** — 機密ファイルの利用向け。暗号化に加え、共有やチーム管理の機能も充実しています。
>
> **Sync.com** — 個人や小規模チーム向け。暗号化や共有リンクの保護機能を備えています。
>
> **MEGA** — 無料容量を重視する人向け。アカウント復旧キーは、安全に保管してください。
>

## ファイル同期

- [Folder Sync](https://play.google.com/store/apps/details?id=dk.tacit.android.foldersync.lite) `Proprietary,TD`- ファイル同期アプリ。フォルダを定期的にSDカードやクラウドへコピーできる。MiXplorerの自動タスクから似たようなことができるため、必須ではない。
- [Syncthing-fork](https://github.com/researchxxl/syncthing-android) - オープンソースのファイル同期アプリ。クラウド不要。完全無料・無制限。
- [DAVx5](https://www.davx5.com/) - カレンダーや連絡先、タスクを同期する
- [LocalSend](https://github.com/localsend/localsend) - Android・iOS・Windows・macOS・Linux間でファイルやテキストを直接送受信できるクロスプラットフォームのファイル共有アプリ。Wi-Fiなどのローカルネットワークを利用し、外部サーバーやインターネット接続なしでデータ転送が可能。


## バックアップ

- [Neo Backup](https://github.com/NeoApplications/Neo-Backup) - Androidのアプリ本体（APK）とアプリデータを丸ごとバックアップ・復元できる高機能バックアップアプリ。複数アプリの一括バックアップ、復元、定期自動バックアップ、バックアップ対象の個別選択に対応。AES-256による暗号化機能も搭載。root権限必須。OAndBackupの後継フォーク。

- [Restoid](https://github.com/hddq/restoid) - Androidのアプリデータや写真・ドキュメントなどを安全にバックアップできる、resticエンジン搭載の高機能バックアップアプリ。重複排除による容量節約、暗号化、差分バックアップ、定期自動バックアップ、部分復元に対応。SFTP・REST Server・Amazon S3互換ストレージ・ローカルストレージなどに保存可能。rootなしでも通常ファイルのバックアップが可能だが、アプリのプライベートデータのバックアップにはroot権限が必要。


## 音楽


- [SimpMusic](https://github.com/maxrave-dev/SimpMusic) ⭐️- YouTube Music の非公式クライアント。広告なし、バックグラウンド再生、ダウンロード可。SponsorBlock、ReturnYouTubeDislike などあり。フォークの[SimpleMusic](https://github.com/Loukious/SimpleMusic)もおすすめ
- [ArchiveTune](https://github.com/rukamori/ArchiveTune) `TD`- YouTube Musicの非公式クライアント。見た目や細かい設定、ローカル音源も重視している。
- [Auden](https://github.com/Yahel0506/Auden)`TD`⭐️- YouTube Musicの非公式クライアント　AppleMusicのデザインにインスピレーションを得ている。
- [Spotui](https://github.com/Spotui/Spotui) `TD` -SpotifyデザインのYouTube Music,TIDAL,Deezer非公式クライアント・Spotifyアカウントと連携し、プレイリスト管理、同期歌詞、楽曲レコメンド、自動再生、再生履歴、お気に入り管理に対応。

- [Metrolist](https://github.com/MetrolistGroup/Metrolist) `TD`- YouTube Musicの非公式クライアント　
- [echo](https://kdroidwin.hatenablog.com/entry/2025/07/30/145603) `TD`- YouTube Music などに対応した音楽プレイヤー。
- [MusicBeatSP](https://github.com/Kdroidwin/MusicBeatSP) ⭐️⭐️`TD`- AppleMusicやMusicoletにインスピレーションを得たローカル音楽に焦点をあてたBitChordやMusicBeatのフォーク シンプルかつカスタマイズ性も高い。ReplayGain、パラメトリックイコライザーや複数キューやタグ管理に対応。AI歌詞作成やAIムード解析、ネイティブDSEE HXなども対応。 YouTube,radiko,音泉,Navidrome、CD取り込み対応。歌詞ソースや1文字ごとの同期歌詞を自動歌詞取得も可能
- [Musicolet](https://play.google.com/store/apps/details?id=in.krosbits.musicolet) `Proprietary,TD`- シンプルでカスタマイズ性も高い使いやすい音楽再生プレイヤー。設定のバックアップ、曲への画像埋め込み、イヤホンボタンのカスタマイズなどが可能。
- [Poweramp](https://play.google.com/store/apps/details?id=com.maxmpz.audioplayer&hl=ja&gl=US) `Proprietary,TD`- カスタマイズ豊富な音楽プレイヤー。Musicolet と人気を二分している。
- [Oto Music](https://play.google.com/store/apps/details?id=com.piyush.music&hl=en_US)`Proprietary,TD` - シンプルで使いやすい音楽再生プレイヤー
- [Retro Music](https://f-droid.org/en/packages/code.name.monkey.retromusic/) - 上記以外の候補。
- [Booming Music](https://github.com/ProjectOrbital/BoomingMusic?tab=readme-ov-file) - 上記以外の候補。
- [RootlessJamesDSP](https://f-droid.org/ja/packages/me.timschneeberger.rootlessjamesdsp/) - イコライザー。
- [Quve](https://github.com/nanbeimerco/Quve) - Android向けのシステム全体に適用できるイコライザー。Waveletより高精度でRootlessjamesDSPより安定して動作する。
- [BoostX](https://github.com/AumGupta/BoostX) `TD`- Androidデバイスの音量をシステム制限以上にブースト。
- [SongSync](https://github.com/Lambada10/SongSync) `TD`- 同期可能な歌詞ファイルを検索してダウンロードできる。マイナーな曲は非対応。
- [Audile](https://github.com/AudileTeam/Audile) - Shazamを利用し流れている音楽を特定
- [AntennaPod](https://github.com/AntennaPod/AntennaPod) - ポッドキャスト(インターネットラジオ)アプリ。
- [Radikall](https://github.com/baudmusic/radikall) `TD`-オープンソースのRadiko アプリ 47都道府県すべてのRadiko局対応
- [Volume Styles](https://play.google.com/store/apps/details?id=com.tombayley.volumepanel&hl=ja&gl=US)⚠️`Proprietary,TD` - 音量調節パネルのデザインを変更。iOS やMIUIなどの見た目も可能。大きさや色を変更したり自作テーマも可能。ただし一部機種はイヤホン接続時のポップアップのときは変更されない。

## ブラウザ

- [Titanium](https://github.com/jqssun/android-titanium-browser) ⭐️⭐️`TD`- Vanadiumをベースとしたプライバシーに配慮したChromium系ブラウザ。chrome拡張機能が使える。

- [IronFox](https://gitlab.com/ironfox-oss/IronFox) ⭐️⭐️`TD`- Firefox のフォークでMullの後継。arkenfox-user.js を使用し、Torブラウザの一部機能が使える。TorBrowserを除くとAndroid最高クラスのプライバシー重視ブラウザ。ほとんどのアドオンが入るが、uBOのみ推奨。
- [Tor browser](https://www.torproject.org/ja/download/#android) `TD`- オニオンルーティングで通信を多段リレーし、匿名化できるブラウザ。ダークウェブにもアクセス可能。
- [Iceraven-OLED](https://github.com/GoodyOG/Iceraven-OLED)⭐️`TD` - Firefox の機能強化版 Iceraven の OLED 版。ホーム画面ショートカットが優秀。
- [Bare Browser](https://github.com/BareBrowser/bare-browser) ⭐️`TD`- 拡張機能に対応したプライバシー重視のブラウザ バックグラウンド再生&動画ダウンロード対応 uBlock Origin標準搭載
- [Aerium](https://github.com/aerium-browser/aerium-browser-android)  `TD`- カスタマイズ性に優れたChromiumフォーク。プライバシーに配慮。chrome拡張機能が使える。
- [Brave](https://github.com/brave/brave-browser) ⭐️ `TD`- 広告ブロック機能がある。chrome拡張機能対応だがまだまだ不安定。BATやAI機能なども備えている。[調整ガイド](https://www.reddit.com/r/MorpheApp/comments/1y5x2sn/expert_patch_guide_how_i_got_brave_true_origin/)
- [Vivaldi](https://vivaldi.com/android/)  `Proprietary,TD`- カスタマイズ性の高いブラウザ。拡張機能対応。PC版Vivaldiとブックマークなどを同期できる。
- [WebLibre](https://github.com/FaFre/WebLibre) ⭐️- Firefoxをベースに、コンテナ・Tor・VPN・広告ブロック・ローカル検索などを統合した高機能ブラウザ。
- [berry browser](https://play.google.com/store/apps/details?id=jp.ejimax.berrybrowser) `Proprietary,TD`- 操作性とUI調整豊富なブラウザ。
- [Feeder](https://github.com/spacecowboy/Feeder) ⭐️- RSSリーダー。全文表示が可能。ブロックリスト対応。
- [Native Alpha](https://github.com/cylonid/NativeAlphaForAndroid)`TD` - WebViewを利用したブラウザ。広告ブロック可能。
- [Select Text to Search](https://f-droid.org/ja/packages/me.zhanghai.android.textselectionwebsearch/) - Androidのテキスト選択メニューにウェブ検索を追加する。
- [Link sheet](https://github.com/1fexd/LinkSheet) `TD`- Android12以降　URLから開かれるアプリの優先順位などを定める。ClearURLs や Fastfoward の機能も使える。

## 5ch

- [ChMate](https://play.google.com/store/apps/details?id=jp.co.airfront.android.a2chMate)⚠️ `Proprietary,TD`- おすすめの5ちゃんねるブラウザ。
- [ChMate dev版](https://deploygate.com/distributions/fc60f65f7ac36afc03e7570f42cf0108884641ca) ⚠️`Proprietary,TD`- dev版。
- [Haiagaru for Morphe](https://github.com/areteruhiro/Haiagaru-Morphe) ⭐️ ️`TD`- ChMate のMorpheパッチ 広告非表示等
- [CuspiDroid](https://github.com/Chipppppppppp/CuspiDroid) ⭐️ `TD`- 5ch 互換の掲示板をブラウザライクな UI で閲覧 OSS 広告なし
- [IOMate](https://github.com/kitadai31/IOMate)  `TD`-5ch.io対応前のChMateで5ch.ioに読み書きするためのローカルプロキシアプリ。今は使えなくなった改悪前のChmateを再び使えるようにする。
- [したらばStorm](https://play.google.com/store/apps/details?id=jp.everystorm.shitarabastorm&hl=ja)`Proprietary,TD` - 軽量でChMateライクなUIを持つ5ちゃんねるブラウザ。
- [APIMateR_Shizuku](https://github.com/areteruhiro/apimater_Shizuku) `TD` - ChMateで5ちゃんねるの過去ログをブラウザではなくアプリ内で見れる。巨人小笠原の奴より優秀。
- [必死チェッカーdroid mod](https://github.com/Kdroidwin/hissi) `Proprietary,TD`- 5ちゃんの必死チェッカービューワー。ブラウザを開かずに ChMate 内で見れるので便利。全画面表示やリンクコピーボタンなども追加。
- [Chnote](https://github.com/Kdroidwin/Chnote) `TD`- AA(アスキーアート)や長文コピペ・定型文の保存、貼り付けを便利にする。Chmateのマッシュルームとしての起動も可能。

## SNS

- [Twitter piko](https://github.com/crimera/piko)⭐️`TD` - Twitterアイコンへ変更、下タブの編集、動画ダウンロード、Twitter feature flags、広告やその他迷惑要素の非表示。
- [Squawker](https://github.com/j-fbriere/squawker)  - プライバシー重視のTwitterクライアント、フォローアカウントの時系列フィード、アカウントのグループ管理、ユーザー・ツイート検索、ローカルブックマークを備えている。
- [SlimSocial for Facebook](https://github.com/rignaneseleo/SlimSocial-for-Facebook) - プライバシーを考慮した軽量なFacebookアプリ。広告ブロック、ダークモード対応。
- [PixEz flutter](https://github.com/Notsfsssf/pixez-flutter) ⭐️`TD` - Pixiv非公式クライアント。人気順検索、広告ブロック、ユーザーミュート機能あり。UIは公式より良い。
- [boorusphere](https://github.com/Kropatz/boorusphere) `TD` - Booru系の画像サイトを見るための専用ビューアアプリ
- [Myinsta](https://t.me/instasmashrepo) `Proprietary,TD`⚠️- Instagram の改造版アプリ。広告ブロックやゴーストモードなど。
- [InstaEclipse](https://github.com/ReSo7200/InstaEclipse) `TD` - Instagram の広告・アナリティクス削除、ゴーストモード。フィードの不要要素を取り除く Xposed / LSPosed モジュール。
- [Instagram piko](https://github.com/crimera/piko)  `TD` - Instagram の改造版アプリ。
- [Infinity for Reddit Morphe](https://morphe-patches.software/?search=infinity+for+reddit#apps:new) `TD` - Reddit クライアント。もちろん英語UI。
- [Aliucord](https://github.com/Aliucord/Manager/) `TD` - Discord の非公式改造クライアント。UIは公式と同じ。カスタムプラグイン、複製アカウント、AMOLEDブラックテーマ、メッセージお気に入り、翻訳機能など。
- [Kettu](https://github.com/C0C0B01/Kettu) `TD` - Discord の非公式改造クライアント。Vendetta のフォークである Bunny のさらにフォーク。Aliucord と違い最新。kettuManager からインストール。
- [Nagram](https://github.com/NextAlone/Nagram) `TD` - NekogramX のフォーク。Telegram の非公式クライアント。翻訳機能あり。
- [NagramXTurbo](https://github.com/temporaryna/NagramXTurbo) `TD` - Nagram X のフォーク。Telegram の非公式クライアント。隠しチャット、iOS風入力バー、ダウンロード高速化、独自アイコン・フォント設定、削除メッセージ保存などの追加機能あり。
- [Forkgram](https://f-droid.org/ja/packages/org.forkgram.messenger/) - Telegram公式フォークの候補。
- [Telegami](https://github.com/aoya111/Telegami) `TD` - Telegram およびその派生クライアント向けの LSPosed モジュール。既読・オンライン・入力中・ストーリー閲覧状態の非表示、削除・編集済みメッセージの表示、ダウンロード高速化などの追加機能あり。
- [LIMEs](https://github.com/2b-zipper/LIMEs) `TD` - LINE の広告削除、タブ削除、アプリ内ブラウザ無効化、既読をつけない機能など。
- [Knot](https://github.com/2b-zipper/Knot) `TD`⭐️-LINEの広告削除　タブ削除、アプリ内ブラウザ無効　など
- [SimpleX Chat](https://f-droid.org/en/packages/chat.simplex.app/)⭐️-  セキュリティ＆プライバシー重視のメッセージアプリ。


## SMS
- [QUIK SMS](https://github.com/octoshrimpy/quik) - SMSアプリ。QKSMS のフォーク。
- [Messages](https://f-droid.org/packages/org.prauga.messages/) ⭐️- 現代風デザインを持つSMS/MMS用メッセージングアプリ。上記のQuickベース。
- [Messages](https://github.com/Kdroidwin/Messages)  `TD`⭐️- 現代風デザインを持つSMS/MMS用メッセージングアプリ。自動でOTPを検出。URL非表示機能を追加した上記のMessagesベース。
- [Copy SMS Code - OTP Helper](https://f-droid.org/packages/io.github.jd1378.otphelper/) - 通知を読み取って、通知からOTPとコードを自動的にコピーできる。

## メール
- [Tuta](https://f-droid.org/ja/packages/de.tutao.tutanota/) ⭐️⭐️- 最も安全な電子メールサービスを自称する。
- [Proton Mail](https://github.com/ProtonMail/android-mail) ⭐️⭐️`TD` 🔍- プライバシー重視の暗号化メールサービス。
- [You Have Mail](https://github.com/LeanderBB/you-have-mail) - Google Play サービス(GMS)のプッシュ通知が使えない環境で Proton Mail の新着メールを通知したい人向け。
- [ThunderBird](https://github.com/thunderbird/thunderbird-android/releases) ⭐️`TD` - メールアプリ。
- [OpenKeychain](https://www.openkeychain.org/) - メールのエンドツーエンド暗号化。

- アプリでなくても良いので、SimpleLoginやAddy.ioなどのメールエイリアスも使うことをおすすめします。

## 本

- [Kahon](https://github.com/AmanoTeam/Kahon) ⭐️- tachiyomi の後継であるmihonのフォーク。漫画を無料で読めるアプリ。自炊したものやネット上などから漫画を読める。mihonとは異なりプライバシーを重視している。レート制限を無視できる。  
  TachiyomiSY、aniyomiなどのフォークもある。
- [tachiyomi J2K](https://github.com/Jays2Kings/tachiyomiJ2K) `TD` - tachiyomi フォーク。動的カテゴリー、漫画情報編集、ライブラリでの並び替え、自動移行、ソースごとのカスタムUAなど。
- [Yōkai](https://github.com/null2264/yokai)⭐️⭐️`TD`  - TachiyomiJ2K のフォーク。NSFW/SFW ライブラリフィルターやローカルソースのメタデータ編集も可能。
- [keiyoushi extensions](https://github.com/keiyoushi/extensions) ⭐️`TD` - tachiyomi / Mihon の拡張機能レポジトリ。
- [ReVooks](https://github.com/Kdroidwin/ReVooks) ⭐️`TD` - 日本語縦書きに対応した高機能な 小説＆漫画リーダー(epub,zip,rar,cbz,pdf,txt,画像等対応)　小説になろう＆カクヨム＆青空文庫対応。Lanczos3対応
- [Pupil](https://github.com/tom5079/Pupil) `TD` - hitomi ビューアー。
- [Novelty](https://github.com/L4Ph/Novelty) `Proprietary,TD`-小説家になろう・カクヨムに対応したビューアー デザインや機能も良い。
- [Perfect Viewer](https://play.google.com/store/apps/details?id=com.rookiestudio.perfectviewer) `Proprietary,TD`- ビューアー。PDF、Zip、RAR対応。フィルターは Lanczos3 推奨。PDFプラグインやファイルソースプラグインも併用推奨。
- [ComittoNxX修正版](https://github.com/comittonxxa2/ComittoNxX) `TD` - Comitto の後継。自炊ビューワー。
- [Kotatsu-Redo](https://github.com/Kotatsu-Redo/Kotatsu-Redo) `TD` - 漫画アプリ


## R18

- [MISSPipe](https://codeberg.org/Kdroidwin/MISSPipe)⭐️ `TD`- MISSAVやPornhub、KiSSJAV ,85poなどを自由に閲覧できる
- [Hentai-Park](https://github.com/twobirdsfly/Hentai-Park)⭐️ `TD`- 同人誌・成人アニメ・JAV・写真集・動画・音声・小説・ゲームなどを複数サイト横断で検索・閲覧できる成人向けコンテンツ集約アプリ。お気に入り管理、更新チェック、ランキング対応



## カメラ関連

- [Google Camera Ports](https://www.celsoazevedo.com/files/android/google-camera/) `Proprietary,TD`⭐️- Pixel以外にも使える。優秀な補正が可能。[解説](https://smartasw.com/archives/5492)
- [OSS DocumentScanner](https://github.com/Akylas/OSS-DocumentScanner) ⭐️`TD` - 写真をスキャンしてデータ化する。
- [vFlatScan mod](https://forum.mobilism.org/search.php?keywords=vflat&sr=topics&sf=titleonly) ⚠️`Proprietary,TD`-スキャナーアプリ 。
- [FairScan](https://github.com/pynicolas/FairScan) - ドキュメントスキャナー、完全オフラインでの画像処理、書類の自動検出・切り抜き・遠近補正、影の軽減・画像補正、複数ページPDF作成、OCR対応
- [GLens KD](https://github.com/Kdroidwin/GLens-KD) ⭐️`TD` - 非公式のGoogle Lensクライアント


- [ShutterSoundToggle](https://github.com/soralis0912/ShutterSoundToggle) ️`TD` - 日本などで強制されるカメラのシャッター音を、Shizuku経由でオン・オフするAndroidアプリ。root不要で、Android 13以降に対応。

## OCR

- [WHOCR](https://github.com/Kdroidwin/WHOCR) `TD`- 画像からテキストを抽出（OCR）、アシスタントとして設定することでアプリ上の選択できないテキストもコピー可能 精度とプライバシー重視


## 画像関連
- [ReFra](https://github.com/IacobIonut01/ReFra)⭐️ - 写真・動画ギャラリー。写真・動画の閲覧やアルバム管理ができる。写真編集、暗号化Vaultに対応。端末内AIによる画像分類・自然言語検索も使える。SMBやNextCloud、immich等にも対応。ネットワーク権限を持たないOffline版もある。
- [QuickPic Gallery Mod](https://github.com/WSTxda/QP-Gallery-Releases/releases) `Proprietary,TD`- ギャラリーアプリ。アルバムをフォルダごとに分けられる。隠しフォルダ機能あり。  
  32bit非対応のスマートフォンは 10.0α 以上を入れる。
- [Gallery (by Ionut Iacob)](https://github.com/IacobIonut01/Gallery?tab=readme-ov-file) - モダンなギャラリーアプリ。UIは少し Googleフォト に似ている。
- [Aves ギャラリー](https://github.com/deckerst/aves?tab=readme-ov-file) - シンプルと多機能を兼ね備えたギャラリーアプリ。
- [Google フォト Morphe](https://morphe-patches.software/?app=com.google.android.apps.photos#apps) `TD`- 無料で無制限、劣化なしでアップロードできる。GmsCore が必須。
- [immich](https://github.com/immich-app/immich) - セルフホストの画像・動画バックアップ。Googleフォトの代替として使える。上級者向け。

## 画像/動画編集

- [LightCraft Android](https://github.com/artcraft-android/lightcraft-android)  `TD` - Lightroom風のOSS写真編集・RAW現像アプリ。露出・ホワイトバランス・カラーミキサー・カラーグレーディング・トーンカーブ・プリセット・レンズ補正・ブラシ/線形/円形/輝度/色域マスク・修復/クローン・非破壊編集・JPG/TIFF/AVIF/DNG書き出しに対応。ローカル完結型。Androidネイティブ実装でベータ版。
- [CalibRaw](https://gitlab.com/uniqx/calibraw)  - GPUアクセラレーション対応のOSS RAW現像アプリ。露出・ホワイトバランス・8バンドカラーミキサー・Point Color・RGB/輝度カーブ・カラーグレーディング・シグモイドトーンマッピング・AI被写体/空/物体マスク・レンズ補正・シャープネス・ノイズ除去・HDR合成・フォーカススタッキングに対応。非破壊編集、ローカルAI処理対応。
- [ImageToolbox](https://github.com/T8RIN/ImageToolbox) ⭐️`TD` - 画像編集に加えて、圧縮、OCR、PDF変換などができる。
> [!NOTE]
> PCを所有しているならGIMPが良い。後述のTesseraを使うことも考えるべきです。
- [RealSR -NCNN(RealSR BigImage)](https://github.com/tumuyan/RealSR-NCNN-Android) ⭐️`TD` - Waifu2x-NCNN、SRMD-NCNN、RealCUGAN-NCNN、RealSR-NCNN、Real-ESRGAN、Anime4KCPP ベース。使い方は難しいが高機能で、ローカルで動く Android 最強クラスのアップスケーラー。
- [LibreCuts](https://github.com/tharunbirla/LibreCuts) -動画編集アプリ
- [FFmpegGUI](https://github.com/marcomorosi06/FFmpegGUI) `TD`- FFmpegのGUI版
- [CapCraft](https://github.com/artcraft-android/capcraft-android) `TD`- CapCutのOSS代替 優秀な動画編集アプリ

## APK関連

- [Morphe](https://morphe.software/) ️`TD`⭐️⭐️-アプリパッチャー 外部ソースを利用することで650以上の様々なアプリを改造できる[外部ソース](https://morphe-patches.software/)
- [Morphe Helper](https://github.com/rushiranpise/helper-for-morphe) `TD`- Morphe Managerから要求された元APKを、APKMirrorやUptodownなどの配布元から探してダウンロードし、確認後にMorpheへ渡すヘルパーアプリ。対応する配布元やバージョンを選べて、VirusTotalスキャンにも対応。
- [LuckyPatcher](https://www.luckypatchers.com/download/) `Proprietary,TD`⚠️⚠️- アプリを改造できる。広告をなくしたり、いろいろなアプリの有料プランに無料で入ったり出来る。(パッチを当てても動作しないアプリが多い。)マルウェアの可能性があるため、インストール非推奨だが一応紹介。非rootで動作するが、Root限定機能もある。
- [APK Explorer&Editor](https://f-droid.org/packages/com.apk.editor/) - アプリを改造できるアプリ。アプリの名前やパッケージ名、アプリ内の表示を変えたり、AndroidManifest.xmlを編集することも可能。
- [ApkRepacker-Revived](https://github.com/userio12/ApkRepacker-Revived) - APKの逆コンパイル・編集・再ビルド・署名ができるAPKエディタ。アプリのコード（Smali）やリソース、AndroidManifest.xmlなどを編集でき、パッチの適用にも対応。分割APK（APKS/XAPK/APKM）の結合機能（AntiSplit）も搭載。
- [Apktool M](https://t.me/apktool_m) ⚠️`Proprietary,TD`- アプリを改造できるアプリ。Playプロテクトに引っかかるときがあるが、おそらく誤作動。
- [AntiSplit M](https://github.com/AbdurazaaqMohammed/AntiSplit-M) `TD` - 分割APK（APKS/XAPK/APKM）を単一の通常の.apkに結合し保存。
- [LSPatch](https://github.com/JingMatrix/LSPatch)⭐️`TD`  - 非root android単体でアプリやapkファイルにxposedをパッチをとして当てれる。確認できているのは disable flag secure / Adblock reborn（一部アプリ） / LIME など。disable flag secureのパッチを当てると漫画アプリやTVerなどでスクショ可能。
- [NPatch](https://github.com/7723mod/NPatch) ⭐️ `TD` - LSPatchのフォーク。UI変更や高速化、最適化、リファクタリングをしている。

- [App cloner](https://appcloner.app/) ⚠️`Proprietary,TD`- アプリを複製できる。複垢におすすめ。権限の変更やアプリにパスワード、IMEI変更、fakegps、ファイアウォール、AndroidTV向けアプリに変更など様々なことが可能。Insularやプライベートスペース、Morpheなどのほうが安全性は高い。
- [AppManager](https://github.com/MuntashirAkon/AppManager) ⭐️- アプリ管理。権限をONOFF切り替えたりAPKファイルのバックアップ等が可能。APK抽出したいだけなら[kanade](https://github.com/alexrintt/kanade)を使うとよい。
- [APK-Toolbox](https://github.com/bl3xand/APK-Toolbox)`TD` -アプリの複製、分割APKのインストール・結合をしたりできる。



## アプリストア/ アプリ更新
- [Aurora store](https://f-droid.org/ja/packages/com.aurora.store/) ⭐️⭐️- Playストア代替。Googleアカウントなしでも使える。
- [Obtainium](https://github.com/ImranR98/Obtainium) ⭐️⭐️- アプリをGithubやF-Droidなどから取得して更新。似たアプリにApkupdaterなどがある。
- [ObtainX](https://github.com/bikram-agarwal/ObtainX)⭐️⭐️- APKMirror更新対応やVirusTotal対応、UI刷新など対応したObtainiumのフォーク
- [Accrescent](https://accrescent.app/) `TD`⭐️⭐️- セキュリティ重視のオープンソースアプリストア。開発者自身の署名鍵をピン留めし、アプリの改ざんや不正な差し替えを検出できる。
- [OrionStore](https://github.com/RookieEnough/Orion-Store) `TD`- アプリ探しに使える



## インストーラー

- [Install with Options](https://github.com/zacharee/InstallWithOptions) `TD` - Android 14 のターゲット SDK 制限のバイパス、特定のパッケージのダウングレード。分割APKのインストールや複数のアプリの一括インストール。
- [InstallerX-Revived](https://github.com/wxxsfxyzm/InstallerX-Revived) ⭐️`TD` - 最強クラスのAndroidインストーラー代替アプリ。APK / XAPK / APKS / APKM / ZIP内のAPK など対応。低いターゲットSDKのブロックをバイパス可能。無駄な警告をカットする。上級者向け。
- [KingInstaller](https://github.com/fcaronte/KingInstaller) `TD` - GooglePlay経由でインストールしたと見せかけるアプリインストーラー。ADBが使えるユーザーならpm installすれば良いだけでこのアプリは不要。


## 自動化

- [Klickr - Smart AutoClicker](https://github.com/Nain57/Smart-AutoClicker)  - 自動操作。自動的にクリックすることで繰り返しのタスクを楽に。
- [Tasker](https://tasker.joaoapps.com) ⚠️`Proprietary,TD`- 色々なことを自動化出来る。特定の座標を指定するプラグインあり。
- [TaskErsettings](https://github.com/joaomgcd/TaskerSettings) `Proprietary,TD`- Taskerのヘルパーアプリ
- [白い熊 自由作業盤](https://github.com/ShiroiKuma0/shiroikuma-jiyusagyoban) `TD` - OpenTaskerをベースに、多数の独自機能を追加したAndroid向け自動化アプリ。Taskerのように、アプリ起動・通知・時刻・端末の状態などをトリガーにして、さまざまな操作を自動実行できる。Shizuku連携によるアプリの凍結・解除や壁紙変更、227種類以上のアクション、オフラインOCRなどにも対応。
- [FRep2](https://play.google.com/store/apps/details?id=com.x0.strai.secondfrep) ⚠️`Proprietary,TD`- タッチ操作を記録・再生できるマクロツール。
- [GKD](https://github.com/gkd-kit/gkd) `TD`- 画面を見て、条件に合うボタンを自動で押す。たとえば 『スキップ』が出たら自動で押すことができる。

## キーボード/ ボタンマッパー

- [Key Mapper](https://f-droid.org/ja/packages/io.github.sds100.keymapper/)⭐️ - 物理キーにショートカットを割り当てられる。Button Mapperでは有料の部分も無料で使える。
- [スミレ](https://github.com/KazumaProject/JapaneseKeyboard) ⭐️⭐️ - プライバシー、カスタマイズ性を重視したキーボードアプリ。
- [Bluetooth Remote ](https://gitlab.com/Atharok/BtRemote) -　スマホをAndroidTV用のリモコンに
- [Tapbar](https://github.com/Earendel-lab/Tapbar) `TD`- ステータスバーや画面上の好きな場所にタップ領域を作り、アプリ起動やクイック操作を割り当てられるアプリ。たとえばステータスバーをタップしてページの先頭・末尾へ移動する操作も設定でき、タップ・ダブルタップ・長押し・スワイプなどに100種類以上の操作を割り当てられる。


## ランチャー関連
- [Super Launcher](https://github.com/tanujnotes/Supernova) ⭐️ - Nova Launcherを意識した高いカスタマイズ性を持つオープンソースランチャー。広告・トラッキングなしだけでなくインターネット権限なしも重視し、NovaやLawnchairからの移行にも対応。旧名はSupernova
- [Nebula launcher](https://github.com/jwlei/nebula-launcher) ⭐️ `TD`- Super Launcherのフォーク
- [Lawnchair](https://lawnchair.app/) `TD`- Pixel Launcherに似たデザインで、カスタマイズ性をそこそこ重視したランチャー。オープンソース。更新頻度が高い。
- [Minma icon pack NEXT](https://github.com/Kdroidwin/Minma-Icon-Pack-NEXT) `TD`- アイコンパック。ダークでシンプル。
- [KWGT](https://play.google.com/store/apps/details?id=org.kustom.widget) `Proprietary,TD`- カスタムウィジェット作成アプリ。
- [Sukko](https://github.com/sadellie/sukko) `TD`-カスタムウィジェット作成アプリ KWGTのOSS代替
- [QuickCursor](https://github.com/micku7zu/QuickCursor) `Proprietary,TD`- 指で操作するトラックパッド＋カーソルアプリ。クローズドソース。
- [Ogesture](https://github.com/tanujnotes/ogesture)`TD` - ジェスチャーアプリ
- [Side bar screen Swiftly Switch](https://play.google.com/store/apps/details?id=org.de_studio.recentappswitcher.trial) ⚠️`Proprietary,TD`- 扇形サブランチャー。
- [fooview](https://play.google.com/store/apps/details?id=com.fooview.android.fooview) ⚠️⚠️`Proprietary,TD`- コピペや翻訳、フローティングメモでマルチタスクが捗る。開発元が…なのが。
- [XGesture](https://github.com/qpst4/XGesture) `TD`⭐️ - Samsungの「One Hand Operation+」＋Quick Cursor＋FooViewを、ローカル処理でまとめたようなアプリ
- [Smartspacer](https://github.com/KieronQuinn/Smartspacer)`TD` - ウィジェット拡張アプリ。Pixel の At a Glance を root なしで拡張できる。
- [DroidOS](https://github.com/Katsuyamaki/DroidOS) `TD`- スマホをPCのような操作に変える Samsung DeX の代替。既存のAndroid上に、独自のウィンドウ管理レイヤーを被せる。
- [YoukiDEX](https://github.com/mrYouki/YoukiDex-Android-Desktop) `TD`- スマホをPCのような操作に変える Samsung DeX の代替
- [Taskbar](https://github.com/farmerbb/Taskbar) `TD`  - AndroidにWindows風のタスクバー・スタートメニュー・最近使ったアプリ一覧を追加し、アプリの起動や切り替えをPCライクにできるランチャー。フローティングウィンドウでの複数アプリ同時利用、Android 10以降では外部ディスプレイを接続したデスクトップモードにも対応。。


## システム
- [Shizuku-Next](https://github.com/rushiranpise/Shizuku-Next) `TD`⭐️⭐️- ADBコマンドやワイヤレスデバッグを用いてシステムAPIにアクセス。Taskerとの連携が可能、起動の自動化強化されたフォーク。AppOps管理機能もあるためApp Ops Permission managerは不要。
- [Better Internet Tiles](https://github.com/CasperVerswijvelt/Better-Internet-Tiles) - インターネット クイック設定パネルをAndroid11のようにして、Wifiパネルを復活させる。
- [Data SIM Tile](https://github.com/Mygod/DataSimTile) `TD`- クイック設定パネルにデータSIMへのアクセスを追加
- [Essentials](https://github.com/sameerasw/essentials) `TD` ⭐️- 必須ツール。クイック設定のカスタマイズ、アプリロック、ボタンのリマップ、ステータスバーのアイコン表示制御、アプリ凍結、フラッシュライトの強度調整など。
- [Everlasting Android Tweak](https://github.com/hari161008/Everlasting-Android-Tweak-New-Repo)`TD` - Androidの操作や見た目をまとめてカスタマイズする多機能ツール。振って懐中電灯を点けるジェスチャー、背面ダブルタップ、クイック設定タイル、ロック画面ウィジェット、音量・振動の調整などを備える。Shizukuを使う機能もある。

- [ShizuTools](https://github.com/legendsayantan/ShizuTools)`TD`⭐️ - システムアプリの削除、アプリのダウングレード、アプリ毎に音量調整、ADBシェルなどの機能が使える凄いアプリである。

- [ColorBlendr](https://github.com/Mahmud0808/ColorBlendr?tab=readme-ov-file) - デバイスのMaterialyouの色変更。微調整。
- [TapTap](https://github.com/KieronQuinn/TapTap)`TD` ⚰️- 背面ダブルタップによるショートカットを追加。
- [System UI Tuner (Tweaker)](https://github.com/zacharee/Tweaker) `TD`- ステータスバーの調整など。
- [Amarok](https://github.com/deltazefiro/Amarok-Hider) - アプリを隠すアプリ。


- [Toolkit Tiles](https://github.com/WSTxda/Toolkit-Tiles) `TD`- クイック設定パネルに新たなタイルを追加


- [NotiFilter](https://github.com/BURG3R5/NotiFilter) - 通知を自動でフィルタリングするツール。通知を自動タップや自動スワイプするツール。有料のBuzzKill の代替。低バッテリー・低メモリ消費。
- [Widgets Anywhere](https://github.com/zacharee/LockscreenWidgets) `TD`- ホーム画面用ウィジェットをロック画面上に配置する。

- [Extinguish](https://github.com/Moderpach/Extinguish) `TD`- 端末で画面がオフの状態でも他のアプリを動かし続けるためのアプリ。


- [phyphox](https://phyphox.org/) - スマホを物理実験用の測定器にできる。

## アプリ凍結&無効化
- [Canta](https://github.com/samolego/Canta) ⭐️- システムアプリを簡単に削除。どれをアンインストールすべきかがわかる。
- [Hail](https://f-droid.org/packages/com.aistra.hail/) - アプリの停止・サスペンドを柔軟に実行できる。バックグラウンドで不要に動き続けるアプリを効率よく制御し、バッテリー消費やリソース使用を抑える。Greenifyなどと似ているがこちらの方が最新OS向けで高機能かつ高性能。
- [NoMoreBackground](https://github.com/adil192/no_more_background) - Androidアプリがバックグラウンドで動くのを制限するためのツール

## 仕事用プロファイル

- [Shelter](https://gitea.angry.im/PeterCxy/Shelter)⭐️ - 「仕事用プロファイル」機能を利用して、アプリをインストールまたは複製できる。隔離されたスペースを提供するオープンソース (FOSS) アプリ。
- [Insular](https://f-droid.org/packages/com.oasisfeng.island.fdroid/) - 「仕事用プロファイル」機能を利用して、アプリをインストールまたは複製できる。隔離されたスペースを提供するオープンソース (FOSS) アプリ。

## デバイス連携・リモート操作
- [KDE connect](https://kdeconnect.kde.org/download.html) - 複数デバイス間でやり取り。説明すると長くなるので省略。使いこなせればかなり凄いアプリ。
- [RustDesk](https://github.com/rustdesk/rustdesk) - TeamViewer の代替。セルフホスティング用に設計されたオープンソースのリモートデスクトップアプリ。
- [droidVNC-NG](https://f-droid.org/ja/packages/net.christianbeier.droidvnc_ng/) - Root権限が不要なVNCサーバー。

## ガジェット管理

- [Gadgetbridge](https://gadgetbridge.org/) - ベンダーアプリ(Sony Sound Connectなど)を必要とせずに、スマートウォッチ、ヘッドフォン、イヤホンなどのさまざまなガジェットをペアリングして管理できる、無料のオープンソースアプリ。
- [PairFree](https://github.com/Omega-Destroyer/PairFree) `TD` - メーカー純正アプリを必要とせずに、Sony、Bose、JBL、Samsung、Appleなど、さまざまなメーカーのワイヤレスイヤホンやヘッドフォンを一元管理・設定できる、無料のオープンソースアプリ。イコライザーやノイズキャンセリング、タッチ操作などの機能を管理できる。
- [CUPS Printing](https://github.com/BenoitDuffez/AndroidCupsPrint)  - AndroidからCUPS対応プリンターやネットワークプリンターへ直接印刷できるオープンソースの印刷サービスアプリ。Android標準のPrint Serviceとして動作し、mDNSによるプリンター自動検出、手動でのプリンター追加、SSL通信、HTTP Basic認証に対応。特定メーカーの専用アプリに依存せず、さまざまなアプリから印刷可能。
- [USB Device Info](https://github.com/alt236/USB-Device-Info---Android) `TD` - Androidに接続されたUSB機器の詳細情報を確認できるハードウェア解析アプリ。USBホストモードに対応し、デバイスクラス、USBパス、Vendor ID（VID）、Product ID（PID）、インターフェース、エンドポイントなどを表示。Android標準USB APIに加え、Linuxの`/sys/bus/usb/devices/`を解析する方式にも対応。

## AI

- [PocketPal AI](https://github.com/a-ghorbani/pocketpal-ai) `TD`- インターネット接続を必要とせずにさまざまなAIと対話できます。DeepSeek R1 も可能。
- [SwitchAI](https://github.com/WSTxda/Plugin-VoiceGPT) `TD`- 好みのAIデジタルアシスタントを簡単に選択、起動、管理


## カレンダー
- [Fossify Calendar](https://github.com/FossifyOrg/Calendar) ⭐️- カスタマイズ性高めでよりモダンで機能豊富なUIを備えたカレンダーアプリ。ウィジェットも優秀。他にもジョルテ、TaskDav、Golendar等も考慮すると良い。
- [Tuta Calendar](https://f-droid.org/packages/de.tutao.calendar/) ⭐️- Tutaの暗号化カレンダー
- [Proton Caldener](https://protonapps.com/protoncalendar-android) `TD`- Proton社のカレンダー

## 天気
- [Breezy Weather](https://github.com/breezy-weather/breezy-weather) ⭐️- OSSでデザインが美しい天気アプリ。F-Droid版では気象庁のデータが使えない。
- [Expressive Weather](https://github.com/nemy-new/Expressive-Weather/) ⭐️`TD`- 気象庁のデータ等を利用した天気アプリ。高精度気象レーダーを備えている。Material 3 Expressive デザイン

## 電卓
- [Opencalc](https://f-droid.org/ja/packages/com.darkempire78.opencalculator/) - シンプルな電卓。あのアプリのようにFacebookいいねボタンがないので良い。
- [Photo math](https://play.google.com/store/apps/details?id=com.microblink.photomath) ⚠️`Proprietary,TD`- 電卓。途中式も教えてくれる。Morpheからアンロック可能。

> [!NOTE]
> LLMを使うのも一つの手
> フロンティアモデルをハーネスつきで使う前提であって、無料で使うことは想定してません。

## 時計
- [Clock](https://github.com/BlackyHawky/Clock) - AOSPベースの時計アプリ。
- [SilentAlarm](https://github.com/izumisagirii/silent-alarm) `TD`- イヤホン専用のプライベート目覚ましアプリ。有線・Bluetooth・USBイヤホンでアラームを鳴らし、イヤホン未接続時は振動のみやスピーカーへの切り替えにも対応。

## PDF
- [MJ PDF](https://apt.izzysoft.de/fdroid/index/apk/com.gitlab.mudlej.MjPdfReader) `TD` - 高機能なPDFビューアー。PDFダークモード対応。他にも secure pdf 等も。
- [PaperKnife+ ](https://f-droid.org/ja/packages/com.paperknifeplus.app/) - プライバシー重視のPDFユーティリティ。結合、分割、圧縮、編集を100%ローカルで実行。

## メモ、記録
- [tasks](https://github.com/tasks/tasks) ⭐️- ToDOリスト。
- [anihyou](https://axiel7.github.io/anihyou/) - Anilist 非公式クライアント。アニメや漫画やライトノベルの記録。
- [VNSRB](https://github.com/Kdroidwin/VNSRB)  `TD`-ノベルゲームの記録 VNDB対応
- [Tonkatsu Box](https://github.com/hacan359/tonkatsu_box)  `TD`- ゲーム・映画・アニメ・漫画・本などをまとめて管理するアプリ
- [YohakuLog](https://github.com/Kdroidwin/YohakuLog/) `TD`- 好きなものを何でも記録。メモ。[記録](https://play.google.com/store/apps/details?id=jp.bondavi.likes.global&hl=ja) の代替
- [Joplin](https://f-droid.org/ja/packages/net.cozic.joplin/) ⭐️- メモアプリ。Markdownも使える。Dropboxを使ってエンドツーエンド暗号化通信で暗号化しながら同期可能。
- [Obsidian](https://obsidian.md/download)`Proprietary,TD` - 個人の知識管理やノート作成のためのアプリ。Markdown形式対応。
- [StoryPad](https://github.com/theachoem/storypad) `TD` - オープンソースの日記・ジャーナルアプリ、時系列ベースのエントリー管理、リッチテキスト編集、写真・動画・音声の追加、タグ・ブックマーク・検索、カレンダー・地図表示、オフライン利用も可能。
- [Orgzly Revived](https://github.com/orgzly-revived/orgzly-android-revived) - モバイル向けのアウトライナー（ノート管理＋ToDoアプリ）
- [Collabora Office](https://www.collaboraonline.com/collabora-office/) `TD`- Microsoft Office の代替。Microsoft Officeとの高い互換性と操作性を追求している。Android版もあり。LibreOfficeのフォーク。
- [Markor](https://github.com/gsantner/markor) `TD` - テキストエディタ
- [Notely Voice: AI Voice to Text](https://github.com/tosinonikute/NotelyVoice) - 音声録音して自動で文字に変換する（音声→テキスト）。
- [PinIt](https://github.com/hawatri/PinIt) `TD`- メモ、チェックリスト、リンク、画像などを保存し、通知欄やホーム画面に常駐させられるAndroid向けメモアプリ。
- [Barcode Scanner](https://gitlab.com/Atharok/BarcodeScanner) - バーコードから、食品・化粧品・ペットフード・本・音楽CDなどの情報を検索

## イラスト

- [Krita](https://krita.org/en/download/) `TD` - オープンソースの本格ペイントアプリ。豊富なブラシエンジン、レイヤー、マスク、手ブレ補正、アニメーション機能などを備え、イラスト、漫画、厚塗り、コンセプトアートなど幅広い制作に対応。Android版も提供されており、タブレットでの本格的なイラスト制作にも使える。


## 健康
- [Stepsy](https://github.com/nvllz/stepsy) - 歩数計
- [OpenVitals](https://codeberg.org/OpenVitals/mobile-app) `TD` - Health Connectの健康データをまとめて管理できる。歩数、睡眠、心拍、HRV、血圧、血糖、体重、SpO₂、ワークアウト、栄養などに対応。
- [Fake Step Writer](https://github.com/ayshishannidhya/fake-step-writer) `TD`- Health Connectに歩数データを書き込む権限を使って、偽の歩数レコードを作る。

## バッテリー
- [AccuBattery](https://play.google.com/store/apps/details?id=com.digibites.accubattery) `Proprietary,TD`- バッテリーの劣化具合を確認できる。

## 録音
- [Cube ACR](https://cubeacr.app/) ⚠️`Proprietary,TD` - 電話録音アプリ。cube ACR helper のインストールが必須。そこまでプライバシーに配慮しているわけではないので注意。インターネット接続させないようにすると良い。このアプリが使えないなら ACR phone & APH を使うと良い。
- [ShizuCallRecorder](https://github.com/kitsumed/ShizuCallRecorder) `TD` - Shizukuを利用して録音する
- [Fossify Voice Recorder](https://github.com/FossifyOrg/Voice-Recorder) - ボイスレコーダー。
- [Scrib](https://github.com/23rd/Scrib) `TD`⭐️-Whisper音声モデルを使用してオフラインで文字起こしを行う。ボイスキーボードとしても利用可能

## 電話

- [Spam Call Blocker](https://github.com/adamff-dev/spam-call-blocker-app) `TD` - 国際電話・迷惑電話などをブロック。Truecaller API、UnknownPhone API、Tellows APIを活用し、複数のデータベースと照合して迷惑電話を判定。手動番号検索や自動着信拒否に対応。
- [CallShield](https://github.com/SysAdminDoc/CallShield) `TD` - 迷惑電話・SMSを検出、ブロック。機械学習（端末内ML）や30以上の検出レイヤー、5万件以上の電話番号データベースを活用。番号の手動ブロック、ホワイトリスト、非通知・番号範囲などの細かなブロックルールにも対応。
- [Fossify Phone](https://github.com/FossifyOrg/Phone) - プライバシー重視でシンプルな電話アプリ

## 連絡先

- [Fossify Contacts](https://github.com/FossifyOrg/Contacts)   - Google連絡先に依存せず、端末内の連絡先を管理できるプライバシー重視のオープンソース連絡帳アプリ。連絡先の検索・編集・グループ分け・お気に入り・vCard形式でのインポート／エクスポートに対応。広告・トラッキングなし、インターネット権限も要求せず、データはAndroidの連絡先データベースで管理。

## ポイント/ウォレット
- [Googleアンケートモニター](https://play.google.com/store/apps/details?id=com.google.android.apps.paidtasks) ⚠️⚠️`Proprietary,TD`- プライバシーを半分売ってアンケートに答えてポイントゲットできる。他のアンケートサイトに比べると面倒くさくない。
- [Catima](https://github.com/CatimaLoyalty/Android) - ポイントカード管理アプリ
スーパー・薬局・カフェの会員カードをスマホにまとめることができる。
- [FossWallet](https://github.com/SeineEloquenz/fosswallet) - FOSS .pkpass ウォレット
- [Stack Wallet](https://github.com/cypherstack/stack_wallet) `TD` - Bitcoin、Monero、Litecoinなど複数の暗号資産をまとめて管理できる、
- [Cake Wallet](https://github.com/cake-tech/cake_wallet) `TD` - Monero（XMR）やBitcoin（BTC）などの暗号資産を保管・送受信・交換できるウォレットアプリ 

## 翻訳
- [Translate You](https://github.com/you-apps/TranslateYou) - プライバシーに配慮した翻訳アプリ。写真から文字起こし可能だが、そこまで精度は高くない。


## 学習
- [AnkiDroid](https://github.com/ankidroid/Anki-Android) - 暗記アプリ。ネット上から単語をダウンロードして覚えられる。英語学習などに使える。
- [QuickDic](https://f-droid.org/packages/de.reimardoeffinger.quickdic/) - オフライン翻訳辞書 

## デジタルウェルビーイング

- [DetoxDroid](https://github.com/flxapps/DetoxDroid) - Androidの使いすぎや依存を防ぐためのデジタルデトックスアプリ。指定したアプリを自動的にモノクロ化・暗転・ぼかし表示し、通知制限、アプリブロック、スクロール依存対策などに対応。常時有効にして、スマホを意識的に使う環境を作れるのが特徴。Shizukuよる追加権限付与にも対応。
- [Nudge](https://github.com/nitulshah/nudge) `TD` - スマホのスクロール依存や無意識なアプリ使用を抑えるプライバシー重視のデジタルウェルビーイングアプリ。Androidのユーザー補助サービスを利用してアプリを横断的にスクロール回数を計測し、リアルタイム表示、日々の利用状況のスコア化、スクロールしすぎた際の通知や休憩促進に対応。データは端末内で処理される。

## 交通
- [SuicaNFC KD](https://github.com/Kdroidwin/suicanfc-kd)  `TD`- suicaやicoca等の残高や乗車降車履歴等の確認。
- [PKPassDownloader](https://github.com/Kdroidwin/PKPassDownloader) `TD`- JetStarの飛行機搭乗チケットを.pkpass形式で取得しFossWalletなどで取得できるようにする。



## マップ関連
- [Vela Maps](https://github.com/PimpinPumpkin/Vela) ⭐️⭐️`TD`- Google マップの見た目・便利さを残しつつGoogleマップを、GMS・Googleアカウントなしで使えるようにした、プライバシー重視のGoogleマップ代替アプリ
- [GMaps WV](https://f-droid.org/en/packages/us.spotco.maps/) ⭐️ - プライバシーに配慮したGoogleマップアプリ。WebViewを利用。
- [Gmaps A](https://github.com/Kdroidwin/GmapsA) `TD`- Gmaps WV の補助アプリ ウィジェット機能を追加する
- [Velawi](https://github.com/Kdroidwin/VelaWi) `TD`- Vela Maps の補助アプリ ウィジェット機能を追加する
- [CoMaps](https://www.comaps.app/download/) - プライバシー重視のマップアプリ　OpenStreetMapベース
- [OsmAnd~](https://f-droid.org/en/packages/net.osmand.plus/) ⭐️ - プライバシーに配慮したマップアプリ。航空写真対応。
- [Geo Share](https://f-droid.org/packages/page.ooooo.geoshare/) - 地図リンク（例：Google Maps のURLなど）を他の地図アプリで開いたり、座標をコピーしたりできるツール。マップアプリを2つ以上使っている方におすすめ。
- [Traccar Client](https://github.com/traccar/traccar-client) `TD`- GPS 位置情報をリアルタイムで追跡・管理。
- [FMD](https://gitlab.com/fmd-foss/fmd-android) - Googleサービスに依存しない、オープンソース版のAndroid端末紛失対策アプリ
- [Headunit Revived](https://github.com/andreknieriem/headunit-revived) `TD`- AndroidタブレットをAndroid Auto(車載ディスプレイ)として使う
- [FakeTraveler](https://f-droid.org/packages/cl.coders.faketraveler/) - 位置情報を偽装
- [GPSLogger](https://gpslogger.app/)- GPSロガー
- [LineageOS関係のアプリ](https://www.apkmirror.com/apk/lineageos/)`TD` - 他にもおすすめ。

## ホームアシスタント

- [Home Assistant Companion (Android)](https://github.com/home-assistant/android) - AndroidからHome Assistantを操作し、通知や端末センサーを連携する公式アプリ（Home Assistantサーバーが必要）
- [WallMode](https://github.com/rvbcrs/WallMode) `TD`- AndroidタブレットをHome Assistantなどのダッシュボード表示用キオスクにする。
- [Homedroid](https://github.com/sudiptacmd/homedroid) `TD` - 使わなくなったAndroid端末を、root化せずに自宅サーバーとして活用するアプリ。WebダッシュボードからSSH、Webサイト公開、Jellyfin、Immich、Home Assistantなどを管理できる（Android端末をサーバーとして使うため、常時稼働させる端末が必要）。

## ドライブ

- [Gearslip](https://github.com/twinksoftware/Gearslip) `TD` - Android Autoの代替として、スマートフォンの地図、音楽、通話、メッセージなどを車載ディスプレイに表示・操作できる。USBまたはワイヤレスで車と接続でき、音声操作、音楽プレイヤー、Webブラウザ、天気・カレンダー表示なども備える。GoogleのAndroid Autoアプリを介さずに動作する。Android Autoの制約から離れて、別の車載インターフェースを使える。

- [moviLink](https://play.google.com/store/apps/details?id=jp.co.toyotaconnected.tlbsapp) `Proprietary,TD` - トヨタコネクティッドが提供する高機能カーナビアプリ。トヨタ純正ナビと同じ音声案内に加え、トヨタ独自の「Tプローブ」交通情報とVICSを活用したリアルタイムの渋滞情報・交通規制情報を反映したルート案内に対応。広い道を優先したルート探索や複数ルートの比較が可能。目的地の事前登録や車載ナビへの転送、駐車後の徒歩ナビ、EV充電スポット・水素ステーションの検索など、ドライブを幅広くサポートする。基本機能は無料で、一部の高度なナビゲーション機能は月額制のプレミアムプランで利用可能。


## 防災

- [MeteoQuake](https://github.com/skotm/MeteoQuake) `TD` - 地震・津波・気象情報を一括表示できる防災ウェブアプリ。リアルタイム震度、緊急地震速報、強震モニタ、雨雲レーダー、台風情報などに対応。PWA対応でスマホアプリのように利用可能。
- EQMonitorなどもあるがこMIT Licenseでアプリ本体のソースコードは公開されているものの、バックエンドはPrivate Repositoryで非公開。サーバー側の処理やデータの取り扱いを第三者が十分に監査できず、位置情報を扱うアプリとして透明性に疑問が残る。バックエンドのOSS化予定もなく、プライバシーを重視するユーザーにはおすすめしにくい。

- [特務機関NERV防災](https://nerv.app/)  `Proprietary,TD` - 地震・津波・噴火・気象警報・河川水位など、幅広い防災情報を迅速に通知する高機能防災アプリ。現在地や登録地点に応じた通知、緊急地震速報のリアルタイム更新、雨雲レーダー、災害時の支援情報共有に対応。位置情報は端末内で区域コードに変換してから送信するプライバシー重視の設計。



## セキュリティ

- [KeePassDX](https://www.keepassdx.com/) ⭐️- オープンソースのオフラインパスワードマネージャー。
- [Bitwarden](https://github.com/bitwarden/android) 🔍⭐️- オープンソースのクラウドパスワードマネージャー。ローカル保存型のKeePassDXを正しく運用すればややセキュリティは上回る可能性があるが、使いやすさはこちらのほうが上。
- [Keyguard for Bitwarden](https://github.com/AChep/keyguard-app) - Bitwarden の Android クライアント。アプリの UX とパフォーマンスに重点を置きつつ、公式 Bitwarden Android アプリが持つすべての機能をサポートする。ただし公式実装との差異があるため、セキュリティは劣る可能性がある。
- [Aegis](https://github.com/beemdevelopment/Aegis) ⭐️- 2FA（二要素認証）アプリ。セキュリティと使いやすさ、良いUIを兼ねそろえている。他のデバイスと同期したい方は Proton Authenticator やEnte Authを勧める。
- [URLCheck](https://github.com/TrianguloY/URLCheck) - URL を開く前に分析（または共有）できるようにする。フィッシング手法からの保護に役立つ。
- [AirGuard](https://github.com/seemoo-lab/AirGuard) - AirTagを発見し、他人からのトラッカーから身を守る。
- [Stay Put](https://codeberg.org/y20k/stayput) - 公共の場所でスマホを充電中、ケーブルが抜かれると大音量のアラームで知らせる盗難抑止アプリ。生体認証または端末の認証情報で解除でき、設定によっては再接続でも解除可能。端末の持ち去りを物理的に防ぐものではない。
- [Cryptomator](https://cryptomator.org/downloads/)🔍⭐️ - クラウドストレージサービスに保存されているファイルを暗号化するためのオープンソースのソフトウェア。
- [VaultExplorer](https://github.com/R0b0To/VaultExplorer) `TD`- VeraCrypt・BitLocker・LUKS・Cryptomatorなどの暗号化された保管庫を開いて、中のファイルを閲覧・暗号化・管理する

## 通信

- [AdGuard](https://adguard.com/ja/adguard-android/overview.html) `TD`- かなりの広告をブロック出来る。LINEの広告も設定によってはブロック可能。NextDNS を使うことでこのアプリと同じくらいのことはできるが、アプリを使ったほうがアプリごとのホワイトリスト・ブラックリスト作成やファイアウォールが可能。
- [WiFi Analyzer](https://github.com/VREMSoftwareDevelopment/WiFiAnalyzer) - WiFi関連のツール。
- [Naiveproxy For Android](https://github.com/Dobiec/NaiveproxyForAndroid) `TD`- Shizukuを使用して naiveproxy を実行する。
- [Mullvad vpn](https://mullvad.net/ja) 🔍⭐️⭐️- 有料VPN。ポート転送はないので注意。
- [Air VPN](https://airvpn.org/) `TD`- 有料VPN。ポート転送あり。
- [ProtonVPN Morphe](https://morphe-patches.software/?app=ch.protonvpn.android#apps) `TD`⭐️ - Android版Proton VPNに非公式パッチを当て、サーバー切り替え待ち時間の削除、カスタムDNSやLAN接続、画面テーマなどを追加・変更するもの。BitTorrentなどのP2P有料サーバーへの接続が無料になるわけではない。
- [Orbot](https://orbot.app/en/) - Torネットワークのクライアントとして動作し、匿名性の高いTorネットワーク上でのWebブラウジングや電子メール送受信、地図ソフトの使用などを実現する。簡単に言うと、ほとんどのAndroidアプリの通信をTor経由にする。上級者向け。
- [TorServices](https://f-droid.org/ja/packages/org.torproject.torservices/) - Orbotを拡張。
- [ShizuWall](https://github.com/AhmetCanArslan/ShizuWall) - 特定のアプリを通信させないようにする。現在はShizuku-nextで代用可能
- [Fieldwatch](https://github.com/OffGridPete/Fieldwatch) `TD`- 周囲に存在するWi-FiアクセスポイントやBluetooth LE機器の電波を受信・検出し、デバイスの種類や特徴を確認できる、無料のオープンソースAndroidアプリ。紛失防止タグやカメラ、ドローンなどの無線機器の検出にも対応。ネットワークへの接続やデバイスとのペアリングを行わず、受信のみで周囲の無線環境を調査できる。


## 開発者向けツール
- [OctoDroid](https://f-droid.org/ja/packages/com.gh4a/) - GitHub クライアント。
- [Acode](https://github.com/deadlyjack/Acode) - 高機能コードエディタ。HTML、CSS、JavaScriptなど多数の言語に対応。プラグイン、コード補完、Webプレビューなども搭載。
- [Squircle CE](https://github.com/massivemadness/Squircle-CE)  - 多数のプログラミング言語に対応したコードエディタ。FTP/SFTP、Git連携、ファイル管理機能も備える。
- [LogFox](https://github.com/F0x1d/LogFox)  - AndroidのLogcat閲覧・記録ツール。Shizuku、Root、ADBに対応。クラッシュやANRの監視も可能。
- [Logcat Reader](https://github.com/logcat-reader/logcat-reader)  - Androidのシステムログを閲覧・検索・保存できる軽量アプリ。


## エミュレーター・互換レイヤー
- [Tessera](https://github.com/daryan044/tessera-linux) `TD`⭐️⭐️- Android端末上でDebian Linuxを動かし、LinuxのGUIアプリをAndroidアプリのように個別ウィンドウで使えるアプリ。DebianやFlathubからアプリを入れられ、端末のテーマに合わせた表示にも対応。rootなしの利用も可能。
- [UserLAnd](https://f-droid.org/ja/packages/tech.ula/) - Android上でUbuntu、Debian、Kaliなどの各種Linuxを動かせるアプリ。
- [Blackbox64](https://github.com/FBlackBox/BlackBox/releases) ⚠️`TD`- Android仮想環境。rootなしでxposed使用可能。
- [VPhoneOS](https://vphoneos.com/mobile/index/) ⚠️`Proprietary,TD`- Android上で別のAndroidを動かせるAndroidエミュレーター。要rootアプリを使える。要求スペックは高い。32bitアプリも動かせる。
- [AEmulator](https://github.com/uxazu/AEmulator) `TD`- Android エミュレーター 
- [Termux（F-Droid ver）](https://f-droid.org/packages/com.termux/) - Linuxを動かせる。SSH接続が可能。Wine（Linux向けWindowsエミュレーター）も使える。revancifyやyt-dlpなども使える。
- [Winlator](https://github.com/brunodev85/Winlator) `TD`⭐️- AndroidでWindowsソフトウェアを動かす（Wine + Box64/Box86系技術の利用）。
- [OGPlay](https://github.com/poping520/OGPlay) ⭐️⭐️ `TD`-Android・Windows・macOS向けのAndroid旧作ゲーム実行環境（2010〜2016年頃のAndroidゲームを、Androidエミュレーターや仮想マシンを使わずに実行。※開発初期段階で対応ゲームは限定的。
- [LightTouch](https://github.com/blake-lucas/LightTouch) `TD` - Android上でiPhone OS 1〜iOS 7を仮想実行。iPhone・iPod touch・iPadの旧端末を再現し、IPAアプリ・ゲームのインストール、Legacy Store、インターネット接続、タッチ操作に対応。
- [iDroid](https://github.com/tiann/iDroid) `TD` - iOSのユーザー空間をネイティブ実行するプロジェクト。iOSのlaunchd・各種システムデーモン・SpringBoardを起動し、iPhoneのホーム画面まで再現。root権限やCPUエミュレーションを必要とせず、Androidアプリとして動作。IPAアプリのインストール、タッチ操作、音声出力、対応GPUでのハードウェアレンダリングに対応（暗号化されていないアプリのみ実行可能）。開発途上。


## ゲームエミュレーター
- [RetroArch](https://www.retroarch.com/index.php?page=platforms) ⭐️- ファミコン、GB、GBC、GBA、DS、3DS、N64、Wii、GC、PSP、PS2などに対応したゲームが遊べる。オープンソース。ちなみに mGBA プラグインはおすすめ。
- [Lemuroid](https://github.com/swordfish90/lemuroid) - NES、SNES、GB、GBA、DS、3DS、N64、PSX、PSPなどに対応したエミュレーター。オープンソース。
- [melonDS](https://github.com/rafaelvcaetano/melonDS-android) `TD`⭐️- DSエミュレーター。オープンソース。
- [Azahar](https://github.com/azahar-emu/azahar) `TD`- Citraのフォーク。ニンテンドー3DSのゲームが遊べる。アップスケーリングあり。
- [AzaharPlus](https://github.com/AzaharPlus/AzaharPlus) `TD`- Azaharのフォーク
- [Eden emulater](https://git.eden-emu.dev/eden-emu/eden) `TD`⭐️- Switchエミュレーター。keys と firmware が必要。
- [Dolphin emulator](https://ja.dolphin-emu.org/download/) - GC / Wii エミュレーター。
- [Cemu Android](https://github.com/SSimco/Cemu) `TD`- Wii U エミュレーター。
- [PPSSPP](https://www.ppsspp.org/download/)⭐️ - PSPエミュレーター。アップスケーリングあり。タッチコントローラー設定変更可能。コントローラー対応。
- [Vita3K android](https://github.com/Vita3K/Vita3K-Android) `TD`- PS Vita エミュレーター。
- [DuckStation](https://github.com/stenzek/duckstation?tab=readme-ov-file#downloading-and-running) `TD`- PS1エミュレーター。
- [NetherSX2](https://github.com/Trixarian/NetherSX2-patch) `TD`- PS2エミュレーター。AetherSX2の改造版。パッチを当てる必要がある。AetherSX2 は公式ページのアーカイブからダウンロードすると良い。


## PCゲーム / ノベルゲーム系
- [Kirikiroid2　V2](https://avn2pointzero.wordpress.com/kirikiroid2/) ⚰️⚠️ `Proprietary,TD`   - PC向けノベルゲーム（吉里吉里）が遊べる。xp3ファイルが表示されないバグを修正済み。認証回避済み。
- [Kirikiroid2-Debloated](https://github.com/enaix/Kirikiroid2-debloated)⭐️`TD` - 元の Kirikiroid2 から不要なものを削除している。
- [Artroid](https://myskrpatch.tistory.com/82)⚠️⚠️`Proprietary,TD` - PC向けノベルゲーム（Artemis Engine）が遊べる。
- [xsystem35-sdl2](https://github.com/kichikuou/xsystem35-sdl2)`TD` - AliceSoft の System 3.x のゲームを遊ぶ。
- [xsystem4-android](https://github.com/kichikuou/xsystem4-android) `TD`- AliceSoft の System 4 のゲームを遊ぶ。
- [Winlator Bionic](https://github.com/StevenMXZ/Winlator-Ludashi) `TD`- ExaGear をおそらくリバースエンジニアリングしたもの。開発途上だが64ビットソフトウェアも対応している。

## ゲーム関連ツール
- [Mantis Gamepad Pro Beta](https://play.google.com/store/apps/details?id=app.mantispro.gamepad) ⚠️`Proprietary,TD`- コントローラー用のスクリーンマッピングアプリ。
- [OpenMapper](https://github.com/kinou-p/android-open-mapper) ️`TD`- コントローラー用のスクリーンマッピングアプリ。 
- [Console Launcher](https://github.com/likeich/console-launcher) `Proprietary,TD`- ゲームランチャー。
- [Console Launcher Arca](https://github.com/Kdroidwin/console-launcher-arca) `Proprietary,TD`-  Console LauncherのDebloated版
- [Titanius Launcher](https://github.com/dsolonenko/titanius-launcher) `TD`- ゲームランチャー。
- [Rotation Control](https://github.com/Charles-3Ready/rotation-control) `TD`- 画面回転制御。強制的に横画面にできる。アプリごとに向きを指定
- [LSFG-Android ](https://github.com/FrankBarretta/LSFG-Android) `TD`フレーム補間

- [GameCore](https://github.com/Dreamucxe/GameCore) `TD`- Android向けのゲーム用オーバーレイ・パフォーマンスモニター・ゲーム別プロファイル管理アプリ。CPUやメモリなどの端末情報を表示し、取得できない値は推測せず「利用不可」と明示。Shizukuによる追加操作や、HUD・プラグインにも対応。ゲーム中の通知を管理する機能も対応
- [AutoCLiKD](https://github.com/Kdroidwin/AutoCLiKD) `TD`- 自動連打アプリ

## その他ゲーム
- [ShogiDroid2](https://sdroid2.siganus.com/) ⚠️`Proprietary,TD`- 将棋アプリ。
- [PGsharp](https://www.pgsharp.com/)⚠️`Proprietary,TD`- ポケモンGO チートアプリ


## AndroidTV/GoogleTV

- [SmartTube F-Droid](https://f-droid.org/packages/app.smarttube.fdroid/) ⭐️- YouTubeの非公式アプリ　様々な機能を持つ　UIカスタマイズが豊富
- [TizenTubeCobalt](https://github.com/reisxd/TizenTubeCobalt) ⭐️`TD`- YouTubeの非公式アプリ　UIが公式アプリとほぼ同じである。
- [Stremio](https://www.stremio.com/downloads) ️`Proprietary,TD` - さまざまなソースから動画を視聴
- [VLC media player](https://nightlies.videolan.org/) - オープンソース。ほとんどの動画拡張子に対応している。画面に合わせてフィットできる。
- [SmartTwitchTV](https://github.com/fgl27/SmartTwitchTV) `TD`- Twitch非公式クライアント

- [Aurora store](https://f-droid.org/ja/packages/com.aurora.store/) ⭐️⭐️- Playストア代替。Googleアカウントなしでも使える。
- [MiXplorer](https://www.apkmirror.com/apk/hootan-parsa/mixplorer-hootanparsa/)⭐️`Proprietary,TD` - 圧縮解凍、FTP、SMB、HTTPサーバー、nomedia作成、無限タブ、クラウドストレージ、USB OTG対応など、非常に高機能なファイラー。
- [MiXplorer Beta](https://www.apkmirror.com/apk/hootan-parsa/mixplorer-beta/)⭐️`Proprietary,TD` - MiXplorer の beta版。
- [MixArchive](https://www.apkmirror.com/apk/hootan-parsa/mix-archive/)`Proprietary,TD` - MiXplorer でzipファイル等を開くアドオン。
- [tvQuickActions](https://play.google.com/store/apps/details?id=dev.vodik7.tvquickactions.free)⚠️⭐️`Proprietary,TD` - TV向けのボタンカスタマイズ
- [Downloader](https://play.google.com/store/apps/details?id=com.esaba.downloader)⚠️⭐️`Proprietary,TD` - APKファイル等をダウンロードするために使うJavascriptをオフにすれば快適に　ADBを用いたインストールをする方は不要
- [Arc Launcher](https://github.com/meddouribadis/arclauncher/)⭐️`TD`-ランチャー
- [Tellyscope](https://github.com/man15h/tellyscope) ⭐️ `TD`-管理・カスタマイズツール（ADB経由でアプリ無効化、APK導入、ファイル転送、広告ブロック、リモコン操作など。Root・PC不要）


## 有料
代替できないものは✨️ それ以外はOSS代替やmod等で解決できる。
- AdGuard `mod`
- VPN系  `ProtonVPN Morphe`  `Debrid系`
- SimpleLogin✨️
- SMSpool✨️
- 1DM+ `mod`
- Poweramp  `MusicBeatSP`
- Musicolet `mod` `MusicBeatSP`
- Nova lancher prime   `Super Launcher`
- FolderSyncPro `mod`   `Mixplorer`
- Cryptomator `mod`
- KWGT Kustom Widget Pro Key   `Sukko`
- KLWP Live Wallpaper Pro Key
- Tasker `mod`  `白い熊 自由作業盤`
- BuzzKill `mod`  `NotiFilter`
- UpNote `mod`  `Joplin`
- オービスガイド ✨️
- ICカードこれひとつ `SuicaNFC KD`

## 端末依存

- [LyricBridge](https://github.com/ShadowBonn21/lyricbridge)  `ColorOS` `TD`-ロック画面歌詞表示ツール（Root不要でColorOSのロック画面歌詞機能を利用し、あらゆる音楽プレイヤーの再生情報を取得してLRCLIBから歌詞を検索・同期表示）



- [HyperCeiler](https://github.com/ReChronoRain/HyperCeiler) `XiaomiHyperOS` `TD`-システムカスタマイズツール（ステータスバー、通知、コントロールセンター、ロック画面、ランチャーなどを細かく変更。Root・LSPosed必須）


- [HyperUnlocked](https://github.com/ukriu/HyperUnlocked) `XiaomiHyperOS` `TD`-隠し機能解放モジュール（追加ロック画面エフェクト、壁紙、バッテリープロファイル、リフレッシュレート設定など。Root必須）



- [Prism](https://github.com/hongducdev/prism) `Galaxy` `TD`-One UIカスタマイズツール（クイックパネル、システムUI、ロック画面歌詞、各種システム機能をカスタマイズ）



- [OneOS](https://github.com/fahadalijaved/OneOS) `Galaxy` `TD`-Android仮想環境切り替えツール（Galaxy端末上でOne UIとは別のAndroid環境を起動・切り替え。Root必須）


## 非推奨
- Videoder ⚠️`Proprietary,TD`
- YMusic ⚠️`Proprietary,TD`
- [Anilab](https://anilab.to) ⚠️`Proprietary,TD`- あるが、Animiru より機能が劣るのであまりおすすめではない。
- [Waifu2x ncnn](https://play.google.com/store/apps/details?id=pro.archiemeng.waifu2x) ⚠️`Proprietary,TD` - 使い方が難しいならありだがクローズドソースで広告＆トラッカーあり。
- [DraStic](https://play.google.com/store/apps/details?id=com.dsemu.drastic) `Proprietary,TD`- DSエミュレーター。すでに終了

- [WEB画像検索・ダウンローダ](https://play.google.com/store/apps/details?id=com.beta9dev.imagedownloader) ⚠️⚠️ `Proprietary,TD`- 改悪されているので微妙。1DMのファイル抽出のほうがおすすめ。
- Nekogram ⚠️⚠️⚠️⚠️`TD`マルウェア
- Cherrygram ⚠️⚠️⚠️⚠️`TD`マルウェア
