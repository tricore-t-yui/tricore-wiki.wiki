## 概要
本案件で使用するTTS機能（テキスト読み上げ）、STT機能（音声認識）についての調査・検証結果になります

## TTS機能について
### ・OpenJTalk（Windows = ◯、Android = ✕）
　　OpenJTalkForUnityというラッパーを使えばかなり楽に導入できるが、Androidは非対応  
　　参考記事  
　　https://rarafy.com/blog/2022/03/03/openjtalk-for-unity/  
　　https://www.hanachiru-blog.com/entry/2022/04/28/120000  
　　SharpOpenJTalkというラッパーが.soファイルが入ってるそうなのでそっちならワンチャン使えるかも？  
　　英単語を読ませるときは工夫が必要かも（空白を開ける（Game Objectみたいな）、カタカナに変換する等）  

### ・VOICEVOX_core（Windows = ◯、Android = ✕）
　　[VOICEVOXのコアライブラリをdll化してUnityで使えるようにする手順](https://unixo-lab.com/unity/voicevox_core.html)を説明してくれてる人がいるのでそちらを参考にすれば導入可能  
　　ただ、dll化する方法しかわからなかったのでAndroidは対応不可  
　　公式がAndroid用の試作ライブラリ（.so）を公開してくれてはいるが使い方がわからず断念  
　　こちらも英単語を読ませるときは工夫が必要そう（辞書データをOpenJTalkのものを使用しているため）  

### ・Androidのネイティブ機能（Windows = ✕、Android = ◯）
　　[Speech And Text in Unity iOS and Unity Android](https://baba-s.hatenablog.com/entry/2023/02/21/090000)というラッパーを使って導入  
　　Quest2で試してみたがうまく動作せず  
　　音声認識機能の方を呼び出そうとしてる人がいたが呼び出せなかったそうなのでネイティブ機能は使えないっぽい？  
　　VIVEなら使えるってこともあるかもしれないがどうだろうなぁ…って感じ  

### ・BytePlusのオフラインTTSツール（Windows = ？、Android = ◯）
　　Android用のSDKがあるらしいが価格が不明（オンライン版は従量課金式っぽいがオフライン版は営業担当に問い合わせてくださいとのこと）  
　　海外の会社なのでやり取りも[ドキュメント](https://docs.byteplus.com/ja/speech/docs/getting-started)とかも全部英語になっちゃう  
　　参考記事等も全然ないのでマジですべてが謎  

## STT機能について
音声認識が必要なのはHololensのみとのことだったのでWindowsで使えるかどうかだけで判断しています

### ・UnityEngine.Windows.Speech の DictationRecognizer
　　標準機能なので参考記事がいっぱいあり導入はかなり楽だった  
　　認識精度があんまりよくないみたいな意見もネットにあったけど使ってみた感じは問題なさそう  
　　オンラインでしか動作しないけど、Hololensはネット繋ぐそうなので問題なし 

### ・Recognissimo（※1）
　　海外産アセットなのでドキュメントとか全部英語  
　　一応ドキュメント丸ごと翻訳かけてサンプルシーン参考にすれば一通り使えるようにはなった  
　　音声認識ツール「Vosk」をパッケージ化したやつみたい  
　　オフラインで動作するので通信状況に左右されないのはいいかも  
　　認識精度も問題なさそう  
　　語彙がどのくらいあるかはわからないので思った通りに文字起こししてくれなかったりはするかも（ざっと使ってみた感じは大丈夫そうだったけど）  

## 現状での結論
TTS機能については、オフライン必須となるとAndroid側の対応が厳しそうです  
VIVEをネットに繋いでいいということになれば外部サービスを利用する形になると思います  
外部サービス候補  
　・Google Cloud  
　・Microsoft Azure  
　・Amazon Polly（**SpeechGenerationForNPC（※2）** がAmazon Pollyを使う形になってるのでそれを使えばおそらく追加で料金はかからない）  
どうしてもオフラインじゃなきゃダメって言われたら…OpenJTalkかVOICEVOXで頑張って対応って感じでしょうか  
一応VOICEVOXの方はQuest2でアプリに組み込めたらしき人がいました（https://twitter.com/ogacyo/status/1653356658905739266?s=20）  

STT機能については、前述したもの（以下ではDictationRecognizer=Ｄ、Recognissimo=Ｒとします）どちらを使ってもよさそうです  
個人的には語彙が問題なさそうならＲでいいんじゃないかと思います（オフラインで動くし）  
ＤはHololensで使ってみてる人がいたと思うので、ＲがHololensで動作しない場合はをＤ使うといいかと思います  

## 補足
<details>
<summary>※1：Recognissimoについて</summary>

　　ネットに全然情報ないので一応シーン上で使えるようになるまでの手順をまとめておきます  
　　完全に把握できてるわけではないのでその辺はご理解ください  

　　１．プロジェクトにRecognissimoのアセットをインポート  

　　２．「StreamingAssets」ってフォルダも一緒にインポートされてるのでそこの「LanguageModels」フォルダに  
　　　　↓のサイトで日本語の言語モデル（smallじゃない方）をダウンロードして入れる  
　　　　https://alphacephei.com/vosk/models  
　　　　日本語しか使わない想定なので他の言語モデルデータは消しちゃっていいかも  

　　３．シーン上に適当にオブジェクト作って「Streaming Assets Language Model Provider」をAddComponentしてインスペクターを設定する  
　　　　Language : Japaneseに設定  
　　　　Language Models -> Element0 -> Language : Japaneseに設定  
　　　　Language Models -> Element0 -> Path : LanguageModels/vosk-model-ja-0.22 を指定  

　　４．更に「Microphone Speech Source」をAddComponentする  
　　　　Device Name は設定しなくてよさそう（おそらく接続されてるマイクのデバイス名が自動設定される）  
　　　　Time Sensitivity もデフォルト値でよさげ（音声を認識エンジンに送信する頻度らしい）  

　　５．更に「Speech Recognizer」をAddComponentしてインスペクターを設定する  
　　　　General Settings -> Model Provider : 自身をアタッチ  
　　　　General Settings -> Speech Source : 自身をアタッチ  
　　　　General Settings -> Auto Start : 起動後に自動で音声認識を開始する場合はチェックを入れる  
　　　　Lifecycle Events : プログラム上で設定する  
　　　　Settings : プログラム上で設定する  

　　６．任意のスクリプトを作成し「Speech Recognizer」で各機能を呼び出したり認識結果取得時の処理を登録したりする  

　　【使用例（RecognissimoTest.cs）】  
```
using System;
using UnityEngine;
using Recognissimo;
using Recognissimo.Components;

public class RecognissimoTest : MonoBehaviour
{
    [SerializeField]
    SpeechRecognizer recognizer;

    [SerializeField]
    StreamingAssetsLanguageModelProvider languageModelProvider;

    [SerializeField]
    TMPro.TMP_InputField status;

    readonly RecognizedText recognizedText = new();

    private void OnEnable()
    {
        // 言語モデルが1つも設定されてない場合は止める
        if (languageModelProvider.languageModels.Count == 0)
        {
            throw new InvalidOperationException("No language models.");
        }

        // 認識開始時の処理設定
        recognizer.Started.AddListener(() =>
        {
            recognizedText.Clear();
            UpdateStatus("");
        });

        // 認識終了時の処理設定
        recognizer.Finished.AddListener(() => Debug.Log("Finished : Recognissimo"));

        // 認識途中の結果取得時の処理設定
        recognizer.PartialResultReady.AddListener(OnPartialResult);

        // 認識結果取得時の処理設定
        recognizer.ResultReady.AddListener(OnResult);

        // 初期化失敗時の処理設定
        recognizer.InitializationFailed.AddListener(OnError);

        // 動作中にエラーが起きた時の処理設定
        recognizer.RuntimeFailed.AddListener(OnError);
    }

    // 認識途中の結果取得時の処理
    public void OnPartialResult(PartialResult partialResult)
    {
        recognizedText.Append(partialResult);
        UpdateStatus(recognizedText.CurrentText);
    }

    // 認識結果取得時の処理
    public void OnResult(Result result)
    {
        recognizedText.Append(result);
        UpdateStatus(recognizedText.CurrentText);
    }

    // エラー時の処理
    void OnError(SpeechProcessorException exception)
    {
        UpdateStatus($"<color=red>{exception.Message}</color>");
    }

    // 音声認識開始
    public void StartRecognize()
    {
        recognizer.StartProcessing();
    }

    // 音声認識停止
    public void StopRecognize()
    {
        // 動作中のみ処理を通す
        if (recognizer.State != SpeechProcessorState.Inactive && recognizer.State != SpeechProcessorState.Finalizing)
        {
            recognizer.StopProcessing();
        }
    }

    // 認識結果のテキスト更新
    void UpdateStatus(string text)
    {
        status.text = text;
    }

    // 認識したテキストを管理するクラス
    private class RecognizedText
    {
        string parthalText;
        string resultText;

        public string CurrentText => $"{resultText} <color=grey>{parthalText}</color>";

        public void Append(Result result)
        {
            parthalText = "";
            resultText = $"{resultText} {result.text}";
        }

        public void Append(PartialResult partialResult)
        {
            parthalText = partialResult.partial;
        }

        public void Clear()
        {
            parthalText = "";
            resultText = "";
        }
    }
}
```

</details>

<details>
<summary>※2：SpeechGenerationForNPCについて</summary>

　　Amazon Pollyを使用してるのでなしってことでしたが念のため使い方はまとめておきます  
　　Quest2で動作確認済み  
　　もとはエディタ上でテキストから音声合成してAudioClipを作成するツールなので、エディタのソースから必要な部分だけ抜き出して使う形になります  
　　アセット内に固有のクラスやライブラリがあるわけではないので、処理を抜き出してしまったらアセットは消してしまって問題ないです  

　　【使用例（SpeechGenerationTest .cs）】  
```
using System.Threading.Tasks;
using System.Collections;
using UnityEngine;
using UnityEngine.Networking;

public class Synthese
{
    public string sentence;
    public string audio;
}

public class SpeechGenerationTest : MonoBehaviour
{
    bool isOperation = false;

    // 使用する音声のタイプ（日本語は以下２つから選択）
    enum VoiceType
    {
        Tanaka,
        Rika
    }
    [SerializeField]
    VoiceType voiceType = VoiceType.Tanaka;

    // 合成される音声のオクターブ値（ピッチ）
    [SerializeField]
    [Range(-1.0f, 1.0f)]
    double octave = 0.0f;
    
    // 読み上げ開始
    public void StartSpeech(string text)
    {
        AudioSource audioSource = GetComponent<AudioSource>();
        if (audioSource.isPlaying)
        {
            audioSource.Stop();
        }

        if (isOperation)
        {
            StopCoroutine("Speech");
        }
        isOperation = true;
        StartCoroutine(Speech(text, () =>
        {
            isOperation = false;
        }));
    }

    // 読み上げ内部処理（Amazon Polly接続中に処理が止まらないようコルーチンにしてます）
    IEnumerator Speech(string text, System.Action callbak)
    {
        string apikey = "kGOdv5yl.oqUd2gMibwhBVp5C6ed57Wpxvs2LUKOW";

        Synthese info = null;

        WWWForm form = new WWWForm();
        form.AddField("sentence", text);
        string s_octave = octave.ToString();
        form.AddField("octave", s_octave.Replace(',', '.'));
        // おそらく↓で読み上げの速度も調整できる
        //form.AddField("speed", "1");

        // テキストを渡して合成された音声のダウンロード先を取得
        using (UnityWebRequest request = UnityWebRequest.Post($"https://ariel-api.xandimmersion.com/tts/{voiceType.ToString()}", form))
        {
            request.SetRequestHeader("Authorization", "Api-Key " + apikey);

            yield return request.SendWebRequest();

            if (request.result != UnityWebRequest.Result.Success)
            {
                Debug.LogError("Error While Sending: " + request.error);
                yield break;
            }
            else
            {
                info = JsonUtility.FromJson<Synthese>(request.downloadHandler.text);
            }
        }

        // 合成された音声を取得
        using (UnityWebRequest request_audio = UnityWebRequestMultimedia.GetAudioClip(info.audio, AudioType.WAV))
        {
            request_audio.SetRequestHeader("x-requested-with", "http://127.0.0.1:8080");

            yield return request_audio.SendWebRequest();

            if (request_audio.result != UnityWebRequest.Result.Success)
            {
                Debug.LogError(request_audio.error);
            }
            else
            {
                AudioClip audioClip = DownloadHandlerAudioClip.GetContent(request_audio);
                AudioSource audioSource = GetComponent<AudioSource>();
                audioSource.PlayOneShot(audioClip);
            }
        }

        callbak();
    }
}
```

</details>