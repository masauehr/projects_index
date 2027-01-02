# 作成したアプリ一覧

詳しくは [projects-index.md](projects-index.md) を参照

全 54 件。タイトルが主リンク、「Repo」は GitHub、「Web」は公開ページ。

## 天気図・数値予報

| 名前 | 内容 | Repo | Web |
|---|---|---|---|
| [tenkizu](https://github.com/masauehr/tenkizu) | 天気図・断面図・エマグラムの作図ツール（GSM・ECMWF・JRA-55・気象庁高層観測、天気図18種） | [Repo](https://github.com/masauehr/tenkizu) | - |
| [mac_wx_lab](https://masauehr.github.io/mac_wx_lab/) | MacBookで気象の物理モデル(WRF)とAIモデル(AIFS)を動かして比べる検証（所要時間・メモリ・結果の違い。公開サイトは閲覧専用で、WRFの感度実験の設定はローカル画面で行う） | [Repo](https://github.com/masauehr/mac_wx_lab) | [開く](https://masauehr.github.io/mac_wx_lab/) |
| [tenkizu_web](https://masauehr.github.io/tenkizu_web/) | tenkizuの図をブラウザで見る（ECMWF/GFS公開・別の図を並べる・実況エマグラム・断面図/エマグラムの自由選択） | [Repo](https://github.com/masauehr/tenkizu_web) | [開く](https://masauehr.github.io/tenkizu_web/) |
| [nwp_chart_web](https://masauehr.github.io/nwp_chart_web/) | 数値モデル天気図ビューア（ECMWF/GFS/AIFS・2モデル比較・断面図/エマグラム作成。GSMはローカル専用） | [Repo](https://github.com/masauehr/nwp_chart_web) | [開く](https://masauehr.github.io/nwp_chart_web/) |
| [nwp_xsection_api](https://github.com/masauehr/nwp_xsection_api) | 断面図・エマグラム作成API（Render用） | [Repo](https://github.com/masauehr/nwp_xsection_api) | - |
| [week_forecast_charts](https://masauehr.github.io/week_forecast_charts/) | 週間〜2週間予報用の天気図（アンサンブル平均・平年偏差・階級確率。標準版・画用紙版） | [Repo](https://github.com/masauehr/week_forecast_charts) | [開く](https://masauehr.github.io/week_forecast_charts/) |
| [long_range_charts](https://masauehr.github.io/long_range_charts/) | 1か月以上の長期予報用の統計図（NOAA CFSv2の平年偏差・三分位確率・SST・循環指標） | [Repo](https://github.com/masauehr/long_range_charts) | [開く](https://masauehr.github.io/long_range_charts/) |
| [weather_chart_vlm](https://masauehr.github.io/weather_chart_vlm/webui/index.html) | 天気図・衛星画像をVLMで解説（日次更新） | [Repo](https://github.com/masauehr/weather_chart_vlm) | [開く](https://masauehr.github.io/weather_chart_vlm/webui/index.html) |
| [gpv_lab](https://masauehr.github.io/gpv_lab/) | 数値予報GPV（気象庁GRIB2）の中身を確認しながら取得・可視化（京大RISHから取得し、pygribとwgrib2で読み比べ。NetCDF変換の突き合わせ・検査ノートブック。ローカルのWebアプリはGSM・MSM・ECMWF・GFSを取得して分布図・時系列・CSVを表示。公開サンプルはNOAA GFSを事前生成した静的版） | [Repo](https://github.com/masauehr/gpv_lab) | [開く](https://masauehr.github.io/gpv_lab/) |
| [wxbc_challenge](https://github.com/masauehr/wxbc_challenge) | 気象ビジネス推進コンソーシアム（WXBC）の「気象庁GPVデータ分析チャレンジ」の学習・作業用（Mac環境構築の手順と、テーマごとの分析） | [Repo](https://github.com/masauehr/wxbc_challenge) | - |

## 気象データ・ビューア

| 名前 | 内容 | Repo | Web |
|---|---|---|---|
| [衛星・レーダー・キキクル App](https://masauehr.github.io/iphone-weather-app/) | 全47都道府県の天気予報・レーダー/衛星（アメダス重ね・台湾対応）・キキクル（React Native + Expo、Web版を公開） | [Repo](https://github.com/masauehr/iphone-weather-app) | [開く](https://masauehr.github.io/iphone-weather-app/) |
| [jaxa_earth_viewer](https://masauehr.github.io/jaxa_earth_viewer/) | JAXA Earth API衛星データ（降水・日射量・土壌水分・SST等）の地図ビューア（JS版・Render/Pages公開） | [Repo](https://github.com/masauehr/jaxa_earth_viewer) | [開く](https://masauehr.github.io/jaxa_earth_viewer/) |
| [tide_viewer](https://masauehr.github.io/tide_viewer/) | 全国166観測所の潮位一覧（観測値＋天文潮位・偏差・ズーム、既定は沖縄7局） | [Repo](https://github.com/masauehr/tide_viewer) | [開く](https://masauehr.github.io/tide_viewer/) |
| [taiwan-weather-viewer](https://masauehr.github.io/taiwan-weather-viewer/) | 台湾の天気ビューア（レーダーと観測363局を重ねて過去3時間を再生・日中併記） | [Repo](https://github.com/masauehr/taiwan-weather-viewer) | [開く](https://masauehr.github.io/taiwan-weather-viewer/) |
| [taiwan-radar-frames](https://github.com/masauehr/taiwan-radar-frames) | 台湾レーダー・地上観測の過去3時間分の静的配信（cron-job.org+Actions、台湾系アプリの共通データ） | [Repo](https://github.com/masauehr/taiwan-radar-frames) | - |
| [m5_mini_weather](https://masauehr.github.io/m5_mini_weather/web/graph.html) | M5Stack CoreS3+ENV IIIによる自宅のミニ気象観測（2026-11-29開始。気温・湿度・気圧を気象庁アメダスと比較するグラフを1時間ごとに自動更新。将来は防水化） | [Repo](https://github.com/masauehr/m5_mini_weather) | [開く](https://masauehr.github.io/m5_mini_weather/web/graph.html) |
| [kaiyo_sokuho_viewer](https://kaiyo-sokuho-viewer.onrender.com/) | 海況ビューア（気象庁の波浪・水温・海流図、海保の海流GIS・海底地形を重畳） | [Repo](https://github.com/masauehr/kaiyo_sokuho_viewer) | [開く](https://kaiyo-sokuho-viewer.onrender.com/) |
| [dry_route](https://dry-route.onrender.com/) | 濡れない経路ナビ（降水ナウキャスト×OSRM） | [Repo](https://github.com/masauehr/dry_route) | [開く](https://dry-route.onrender.com/)<br>[Google Cloud版](https://dry-route-1006853881069.asia-northeast1.run.app/) |
| [jma_navigator](https://jma-navigator.onrender.com/) | 気象庁HP案内アシスタント | [Repo](https://github.com/masauehr/jma_navigator) | [開く](https://jma-navigator.onrender.com/) |
| [typhoon_forecast_viewer](https://github.com/masauehr/typhoon_forecast_viewer) | 台風予報円・進路線のスマホ向けビューア（雛形のみ・未実装） | [Repo](https://github.com/masauehr/typhoon_forecast_viewer) | - |
| [okinawa_climate_lab](https://masauehr.github.io/okinawa_climate_lab/) | 沖縄4地点の真夏日と熱帯夜の長期変化（1966〜2025年・気象庁の観測値） | [Repo](https://github.com/masauehr/okinawa_climate_lab) | [開く](https://masauehr.github.io/okinawa_climate_lab/) |
| [beachball_decoder](https://masauehr.github.io/beachball_decoder/) | 震源球を直感的な図へ変換（ブロック図・地表初動マップ。ブラウザ版・Python版） | [Repo](https://github.com/masauehr/beachball_decoder) | [開く](https://masauehr.github.io/beachball_decoder/) |
| [lichens](https://masauehr.github.io/lichens/) | 地衣類フォトマップ（写真アプリから自動抽出し地図で公開） | [Repo](https://github.com/masauehr/lichens) | [開く](https://masauehr.github.io/lichens/) |
| [map_registry](https://masauehr.github.io/map_registry/) | 申請制・承認制の地図登録システム | [Repo](https://github.com/masauehr/map_registry) | [開く](https://masauehr.github.io/map_registry/) |

## MCP・自動ダイジェスト

| 名前 | 内容 | Repo | Web |
|---|---|---|---|
| [jma-mcp](https://github.com/masauehr/jma-mcp) | 気象庁APIをMCPサーバーとして公開（全23ツール：予報・警報・台風・潮位・記録更新など。Claude Codeから利用） | [Repo](https://github.com/masauehr/jma-mcp) | - |
| [jma-mcp-remote](https://github.com/masauehr/jma-mcp-remote) | JMA MCP のHTTP/SSEリモート版（Render） | [Repo](https://github.com/masauehr/jma-mcp-remote) | - |
| [jma_weather_report](https://github.com/masauehr/jma_weather_report) | 気象庁APIの天気予報をGitHub Actionsで定期取得しMarkdownレポートとして公開 | [Repo](https://github.com/masauehr/jma_weather_report) | - |
| [weather_digest](https://masauehr.github.io/weather_digest/) | 気象・気候・防災ニュースの週次・月次ダイジェスト（複数LLMの比較つき） | [Repo](https://github.com/masauehr/weather_digest) | [開く](https://masauehr.github.io/weather_digest/) |
| [ai_news](https://masauehr.github.io/ai_news/) | 生成AI最新情報の週次・月次ダイジェスト（Ollama/Haikuの比較つき） | [Repo](https://github.com/masauehr/ai_news) | [開く](https://masauehr.github.io/ai_news/) |
| [automated-data-collector](https://github.com/masauehr/automated-data-collector) | 気象・経済・AIの情報を自動収集・要約しSlack/Blueskyへ配信（Bluesky毎朝投稿はlaunchd+Claude Code CLI+MCP） | [Repo](https://github.com/masauehr/automated-data-collector) | - |
| [RAG_met](https://github.com/masauehr/RAG_met) | 気象・業務データのRAGチャットボット | [Repo](https://github.com/masauehr/RAG_met) | - |

## AI・機械学習の学習

| 名前 | 内容 | Repo | Web |
|---|---|---|---|
| [anomaly_lab](https://github.com/masauehr/anomaly_lab) | 日次発電量で異常検知を学ぶ | [Repo](https://github.com/masauehr/anomaly_lab) | - |
| [rl_lab](https://github.com/masauehr/rl_lab) | 強化学習を自作の迷路・崖・蓄電池で学ぶ | [Repo](https://github.com/masauehr/rl_lab) | - |
| [recsys_lab](https://github.com/masauehr/recsys_lab) | 推薦システムを合成データで学ぶ | [Repo](https://github.com/masauehr/recsys_lab) | - |
| [rain_ml_lab](https://github.com/masauehr/rain_ml_lab) | 午前の観測から午後の大雨を当てられるか（沖縄本島7〜9月・ExtraTreesをRandomForest等と比較。気象庁データ） | [Repo](https://github.com/masauehr/rain_ml_lab) | - |
| [precip_unet_lab](https://github.com/masauehr/precip_unet_lab) | 粗い格子の降水量予報を細かい格子へ補正するU-Netを合成データで学ぶ | [Repo](https://github.com/masauehr/precip_unet_lab) | - |
| [dl_forecast_lab](https://github.com/masauehr/dl_forecast_lab) | 深層学習の時系列予測を合成データで学ぶ | [Repo](https://github.com/masauehr/dl_forecast_lab) | - |
| [image_augment_lab](https://github.com/masauehr/image_augment_lab) | データ拡張を学ぶ演習 | [Repo](https://github.com/masauehr/image_augment_lab) | - |
| [plate_reader_lab](https://github.com/masauehr/plate_reader_lab) | ナンバー風合成画像の読み取りミニシステム | [Repo](https://github.com/masauehr/plate_reader_lab) | - |
| [typhoon_track_dl](https://github.com/masauehr/typhoon_track_dl) | ベストトラックで台風進路の月別傾向をSOM探究 | [Repo](https://github.com/masauehr/typhoon_track_dl) | - |
| [typhoon_wind_dl](https://github.com/masauehr/typhoon_wind_dl) | ERA5風速分布をCNNで学習し台風の傾向を探究 | [Repo](https://github.com/masauehr/typhoon_wind_dl) | - |
| [1bit_LLM](https://github.com/masauehr/1bit_LLM) | 8GB MacBookで動かす1ビット量子化LLMの実験 | [Repo](https://github.com/masauehr/1bit_LLM) | - |
| [cloud_sim](https://github.com/masauehr/cloud_sim) | PySDMによる雲物理シミュレーション検証 | [Repo](https://github.com/masauehr/cloud_sim) | - |
| [solar_curtailment_kyushu](https://github.com/masauehr/solar_curtailment_kyushu) | 太陽光の出力制御は天気で説明できるか（九州） | [Repo](https://github.com/masauehr/solar_curtailment_kyushu) | - |
| [weather_hackathon_ideas](https://masauehr.github.io/weather_hackathon_ideas/) | 気象×生成AIのアイデア集 | [Repo](https://github.com/masauehr/weather_hackathon_ideas) | [開く](https://masauehr.github.io/weather_hackathon_ideas/) |
| [audio_transcriber](https://github.com/masauehr/audio_transcriber) | faster-whisperによるローカル音声文字起こし | [Repo](https://github.com/masauehr/audio_transcriber) | - |

## 開発・その他

| 名前 | 内容 | Repo | Web |
|---|---|---|---|
| [tonari_no_mago](https://github.com/masauehr/tonari_no_mago) | 画面ガイド・やさしい表示・詐欺文面判定のChrome拡張（Phase0〜4完了・一旦終了） | [Repo](https://github.com/masauehr/tonari_no_mago) | - |
| [openclaw_setup](https://github.com/masauehr/openclaw_setup) | OpenClawのMac導入作業記録 | [Repo](https://github.com/masauehr/openclaw_setup) | - |
| [claude_writing](https://github.com/masauehr/claude_writing) | Claude Codeで文章を書くノウハウ集 | [Repo](https://github.com/masauehr/claude_writing) | - |
| [marp_slides](https://github.com/masauehr/marp_slides) | Markdown→PPTX/PDFスライド自動生成 | [Repo](https://github.com/masauehr/marp_slides) | - |
| [setup_guide_ext](https://github.com/masauehr/setup_guide_ext) | 各サービスの設定画面を案内するChrome拡張 | [Repo](https://github.com/masauehr/setup_guide_ext) | - |
| [night_coder](https://github.com/masauehr/night_coder) | 夜間にClaude Codeでコード生成する仕組みの設計（【未完成】Phase 0・設計段階） | [Repo](https://github.com/masauehr/night_coder) | - |
| [votoms_study](https://github.com/masauehr/votoms_study) | 装甲騎兵ボトムズの全体像を深掘りする分析（読み物中心） | [Repo](https://github.com/masauehr/votoms_study) | - |
| [product_screens](https://masauehr.github.io/product_screens/) | 公開中のWebプロダクトを実画面で一覧 | [Repo](https://github.com/masauehr/product_screens) | [開く](https://masauehr.github.io/product_screens/) |

<!-- このファイルは build.py で自動生成。直接編集しない -->
