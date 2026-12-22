# VocalGzzio v8.2.1 更新内容 — Cubase ＆ 全DAW VST3 鉄壁安定エディション（2026年12月23日公開）

**Windows 10/11 ＆ macOS Universal（Apple Silicon / Intel）同時リリース**  
- **無料体験版（0円）**: [GitHub Releases v8.2.1](https://github.com/gzzio1989/VocalGzzio/releases/tag/v8.2.1) ／ [BOOTH 商品ページ](https://gzzio.booth.pm/items/8764003?v=v8.2.1)
- **製品版（税込 2,500円・買い切り・Win/Mac両方同梱／購入済みの方は0円無償アップデート）**: [BOOTH 商品ページ](https://gzzio.booth.pm/items/8764003?v=v8.2.1)

---

## 1. Cubase Pro / Artist / Elements・Studio One・REAPER 等の VST3 不定期クラッシュ＆終了時フリーズを7系統すべて根治
Cubase 環境で「しばらく使っていると不定期に落ちる」「ポップアップを開いたままウィンドウを閉じると落ちる」「終了時に固まることがある」という現象を徹底監査し、以下の **7つの技術的原因** をすべて解消しました。

1. **Cubase バックグラウンド自動保存（Auto-Save `.bak`）と UI 操作の `ValueTree` データ競合を完全排他化**:
   - Cubase は録音・編集中、バックグラウンドワーカースレッドから定期的に `IComponent::getState`（`getStateInformation`）を呼び出します。従来は UI スレッドでのプリセット切替・A/B比較・チューナー設定書換と非同期に `apvts.state` へアクセスしていたため、タイミングが重なるとメモリアクセス違反が発生していました。
   - 全 `ValueTree` 読み書き・XML シリアライズ・A/B スナップショットを再帰ロック（`stateTreeLock`）で完全直列化し、VST3 ホストへのパラメータ通知前にロックを解放することでデッドロックもゼロにしました。
2. **ポップアップ（`CallOutBox`）を開いたままプラグインウィンドウを閉じた／削除した際の非同期解放クラッシュ根絶**:
   - JUCE 8 の `CallOutBox::launchAsynchronously` は閉鎖後の次フレーム（`ModalComponentManager::handleAsyncUpdate`）で非同期に中身を破棄するため、全88種プリセットパレット・MIDI設定・ボイチェン・ステージパネル・効果一覧等を開いたままプラグイン窓を閉じると、既に破棄されたエディタや `APVTS` を参照してクラッシュしていました。
   - 全11種のポップアップに `EditorPopupLifecycleHook` を導入し、エディタ破棄時点で同期デタッチ＆タイマー・アタッチメント即時解除を行う管理機構（`launchManagedCallOut` / `closeAllManagedCallOuts`）へ統一しました。
3. **非同期コールバック（`MessageManager::callAsync` / `FileChooser`）および設定ファイル保存オブジェクトの寿命保護**:
   - `prepareToPlay` からの非同期デバイス監視やミニバー／パレット遷移の `callAsync` をすべて生存フラグ（`processorAliveFlag`）および `Component::SafePointer` で保護し、`ApplicationProperties` の破棄順序を `content` / `LookAndFeel` より後に修正しました。
4. **Cubase `ASIO-Guard`（先読み並列オーディオスレッド）と UI リセット／SE初回合成のスレッド競合解消**:
   - UI からの全体リセット（`resetExtendedLiveStates` / `resetToCleanNeutralState`）が `ASIO-Guard` 実行中の `processBlock` と衝突しないよう、ロックフリー遅延リセットマスク＋軽量スピンガードへ刷新し、ライブSEの初回遅延合成もアトミック状態遷移で保護しました。
5. **大バッファ（`> 1024 samples` オフライン書き出し・高倍率ASIO-Guard）時の Shimmer Reverb ＆ ダッキングバッファ境界保護**:
   - Shimmer Reverb の RMS リミッタ走査範囲を内部固定長（`<= 1024`）へ厳密クランプし、ダッキングバッファ（`duckGainBuf`）を起動時事前確保（オーディオスレッド再確保ゼロ）に統一しました。
6. **Cubase 終了時（Windows ローダーロック下 `FreeLibrary`）の静的画像リソース解放ハング防止**:
   - 最後のエディタ（`GzzioLnF`）が閉じた時点で、フォントだけでなく四季テーマの共有マスター画像（`ThemePainter::releaseSharedImages`）も確実に解放し、DLL アンロード時の GDI+/WIC デッドロックを防止しました。
7. **ゲームパッド非接続時の Win32/HID ポーリング負荷を `98.8%` 削減**:
   - 複数トラックに挿した際の `XInputGetState` / `joyGetPosEx` 呼び出し嵐（従来1画面あたり毎秒240回）を、非接続時 `2.0秒` 間隔の軽量検出スロットル＋非表示ウィンドウ時の自動休止へ最適化しました（接続時は従来通り `20 Hz` 即応）。

---

## 2. `v8.2.0` の最新機能もすべて完全収録
- **歌い出し・喋り始めホワイトノイズゼロ DSP**（ノイズ除去直後の高域サフサフ浮きを根絶）
- **20 Hz 〜 20,000 Hz フルレンジ手動パラメトリックEQ（`±15 dB` ブースト＆カット ＋ `20 Hz` ローカット完全バイパス）**
- **外部入力ハードウェア／バッファ異常診断モニター**（前段のバッファ不足プツプツ音・AG警告ピー音・ADC飽和を自動切り分け）
- **世界主要DTM 15言語・全88種パレット100%ネイティブ翻訳 ＆ 高視認大文字UI**
- **SYNCROOM オケ馴染みテープ接着（MIX 10）＆ OBS `-3.5 dBTP` 合算不割ヘッドルーム**

（全 **88本** の C++ 自動回帰テスト＋新設 `dsp_v821_cubase_stability_torture_audit` 過酷並列ストレステストを Windows / macOS 両環境で 100% パス検証済み）
