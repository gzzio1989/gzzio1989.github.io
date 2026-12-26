# VocalGzzio v8.3.0 更新内容 — Pro-Stealth ＆ Additive Studio Edition（2026年12月26日公開）

**Windows 10/11 ＆ macOS Universal（Apple Silicon / Intel）同時リリース**  
- **無料体験版（0円）**: [GitHub Releases v8.3.0](https://github.com/gzzio1989/VocalGzzio/releases/tag/v8.3.0) ／ [BOOTH 商品ページ](https://gzzio.booth.pm/items/8764003?v=v8.3.0)
- **製品版（税込 2,500円・買い切り・Win/Mac両方同梱／購入済みの方は0円無償アップデート）**: [BOOTH 商品ページ](https://gzzio.booth.pm/items/8764003?v=v8.3.0)

---

実機（REAPER 等）での徹底的な生歌唱検証から見えた実用面の課題を一つひとつ根本から再設計し、**「ライブで使ってもバレないプロ仕様の自然さ」「全モード歪みゼロ」「足し算で使えるストレスゼロの操作性」**へ全面刷新しました。

## 1. バレないプロ仕様の歌うま補正 ＆ 自然なピッチ支援
- **自然な人間味を守る滑らかなデッドゾーン設計**: ライブや歌枠で使っても「補正をかけている」と悟られないよう、自然なピッチ揺らぎをそのまま通す滑らかなデッドゾーン（`±11c` / `±8.7c`）と連続回復カーブを採用しました。
- **シュワシュワ感・機械感の排除**: 語尾ビブラートでのジェットフランジャー干渉や、地声（チェストボイス）のザラつき・不自然なフォルマント変調をゼロ化し、原音の艶と抑揚を保ったまま安定感だけを底上げします。

## 2. SYNCROOM ガード全7モード ＆ 劣化マイク修復の完全ゼロ歪み化
- **「夜・小声フルボイス」「ポップノイズ防御＆音程明瞭」「デュエット・スマホ」「オケ馴染み接着（OBS -3.5 dBTP 安全天井）」を全面再チューニング**: 過大入力・強いアタックでも音が硬く当たったり割れたりせず、滑らかな光学式エンベロープで歌い心地よく整います。
- **無歪み『劣化マイク修復（標準・ディープ）』**: 正常なボーカル入力では原音相関 **`r = 1.000000`**（歪み 0.00%）を厳格に維持しつつ、壊れかけマイクの母音中パリパリ放電スパイク（`+21.5 dB` 抑制）や風防サフサフ雑音（`+10.9 dB` 抑制）だけを的確に除去します。
- **チャタリングしないノイズゲート**: `-6 dB` ヒステリシス＋`90 ms` ホールドへ改善し、小声の語尾がパタパタ途切れる誤動作を解消しました（初期状態は OFF）。

## 3. フラット加算式スタート ＆ 全88プリセット残響ゼロ（ドライ基準）
- **「エフェクトは必要な分だけ足す」スタジオ原則**: 初期起動時はリバーブ・コンプ・ノイズゲート・歌うま補正・AI学習をすべて OFF とし、全88プリセットも残響ゼロ（ドライ基準）に統一しました。疾走ロックや弾き語り等の即戦力プリセットも、切り替えた瞬間から明瞭な音で歌えます。
- **勝手な設定上書きの完全根絶**: 画面遷移やプリセット切替を行っても、ユーザーが設定した「声をつぶさない」等の状態が勝手に変更されません。

## 4. 部屋ノイズ学習の全プリセット共有 ＆ 時間無制限ライブ「AI学習」
- **ノイズ測定データの永続共有**: 部屋の環境ノイズ学習データ（`dnLearned`）はプリセット切替・A/B比較・通常リセットを行っても消えず、全プリセットでそのまま引き継がれます（消したいときだけ明示的に「ノイズ学習リセット」を実行）。
- **名称統一 ＆ リアルタイム無制限AI学習**: ラベルを直感的な **「AI学習（AI Learn）」** へ統一し、歌自動／トーク自動では8秒制限を撤廃。実際に歌いながらリアルタイムで学習・最適化を続け、納得のいく音になった瞬間にクリックで確定できます。

## 5. 🌸ゆるふわ縦型ジューススライダー復元 ＆ 高FPS滑らかチューナー ＆ 視認性改善
- **縦型フルーツジューススライダーの復元**: ご好評いただいていた「🌸ゆるふわ」モードの縦型フルーツジュースUIを美しく復元しました。
- **軽量化モードでも高FPS滑らか追従**: 入出力メーター・音程チューナーとも `30〜45 FPS` の滑らかな更新へ改善し、オートチューン OFF 時でもリアルタイムに音程を正確に視認できます。
- **詳細画面の常時「入出力（モノラル／ステレオ）」切替 ＆ 拡大文字の歴代バージョン一覧**: 詳細画面の全タブで常時モノラル／ステレオ入出力にアクセス可能にし、3軸コンボボックスの文字潰れ解消および歴代バージョン一覧のフォント拡大（`16.5px` スクロール対応）を実施しました。

## 6. 13ボタン自由割り当て「ゲームコントローラー設定パネル」新搭載
- 配信中・演奏中のハンズフリー操作を自在にカスタマイズできる **13ボタン自由割り当て設定パネル** を新設しました。
- 歌枠・SYNCROOM・弾き語りですぐ使える **推奨3プリセット** を収録し、変更内容は自動保存されます。

## 7. 恒久品質ルール台帳 ＆ 全91スイート自動回帰・音声品質監査パス
- ユーザー様からのご指摘を恒久チェックリスト（`docs/USER_QUALITY_RULES.md`）としてリポジトリへ組み込み、全 **91スイート** の自動回帰・波形連続性・音割れ／無音途切れ遮断ゲートを Windows / macOS 両環境で 100% パス検証済みです。

---

## English Summary — VocalGzzio v8.3.0 (Pro-Stealth & Additive Studio Edition)
- **Undetectable Pro Singing-Skill & Pitch Support**: Smooth `±11c` human deadzone eliminates robotic artifacts, tail-vibrato flanging, and chest-voice fuzz—safe for live singing and streams.
- **Zero-Distortion SYNCROOM Guard (Modes 1–7) & Broken-Mic Repair**: Retuned Night Full-Voice, De-Plosive/Pitch-Focus, Duet/Phone, and Optical Oke-Glue (`-3.5 dBTP` OBS ceiling) with zero clipping; Broken-Mic Repair keeps clean vocals completely transparent (`r = 1.000000`) while removing real electrical crackles and sponge chuffing.
- **Flat Additive Startup & All-Dry Presets**: Starts completely flat (reverb, comp, gate, singing-skill, and AI learn OFF) with all 88 presets dry by default; user settings such as anti-crush are never silently overwritten on view switches.
- **Shared Room-Noise Profile & Unlimited Live AI Learn**: Room noise profiles persist cleanly across preset switches and A/B compares (cleared only via explicit Noise Reset); live vocal/talk AI learning runs continuously until you click to lock.
- **Restored Yurufuwa Vertical Juice Sliders, Smooth High-FPS Tuner & Detailed Mono/Stereo I/O**: Smooth 30–45 FPS meters and tuner even in Lite mode, always-visible Mono/Stereo I/O across all Detailed tabs, legible large-font Legacy Version viewer, and a new **13-Button Customizable Gamepad Mapping Panel** with 3 curated presets.
- Certified across **91 automated DSP, UI, continuity, and release-gate test suites** on Windows & macOS Universal, with native **15-language UI**.
