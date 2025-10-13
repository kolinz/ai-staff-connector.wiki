# はじめかた
まずは無料でスタートできるようにローカル運用のやり方について書きます。

# 事前準備
AI Staff ConnectorをインストールするPCまたはオンプレミス環境のサーバーに、下記をインストールします。
* Python 3.12.x
  * Pythonの[公式サイト](https://www.python.org/)からインストーラーをダウンロードしてインストールするか、Microsoft Storeの[Python3.12](https://apps.microsoft.com/detail/9ncvdn91xzqp?hl=ja-JP&gl=JP)からインストールする。
* Virtual Audio Cable
  * WindowsおよびMacの場合は、Virtual Audio Cableの[公式サイト](https://vb-audio.com/Cable/)から、Zip形式のインストーラーをダウンロードしてインストールする。Linuxでは、PulseAudioなどで、Vitual Audio Cableと同じことを行う。
* Docker Desktop
  * Docker Desktopの[公式サイト](https://www.docker.com/ja-jp/products/docker-desktop/)にアクセスし、インストーラーをダウンロードしてインストールします。
* Ollama
  * Ollamaの[公式サイト](https://ollama.com/)にアクセスし、インストーラーをダウンロードしてインストールします。
* IBM Granite 4 
  * Ollamaのインストール後、Ollamaを起動し、下記のコマンドを実行します。
  * 
* Dify Community

* VOICEVOX
* Node-RED
  * Node-REDをインストールするために、Node.jsが必要なので、Node.jsをNode.jsの[公式サイト](https://nodejs.org/ja/)からインストーラーダウンロードし、インストールする。Node.jsのバージョンは、LTSと付いているものが良い。
  * Node-REDの公式サイトの[Getting Started](https://nodered.org/docs/getting-started/)をもとに、Node-REDをインストールする。

# AI Staff Connectorのインストール
* Pythonライブラリのインストール
  * AI Staff ConnectorAI Staff Connectorに必要やPythonライブラリをインストールします。下記のコマンドを実行します。
  * Windows環境の場合
    * `git clone https://github.com/kolinz/ai-staff-connector.git`
    * `cd ai-staff-connector`
    * `python -m venv myvenv`
    * `.\myvenv\Scripts\Activate.ps1`
    * `pip install --upgrade pip`
    * `python.exe -m pip install --upgrade pip`
    * `pip install ibm-watson pyaudio SpeechRecognition python-dotenv requests openai faster-whisper flask`
  * Mac環境の場合
    * `brew update`
    * `brew install portaudio`
    * `git clone https://github.com/kolinz/ai-staff-connector.git`
    * `cd ai-staff-connector`
    * `python -m venv myvenv`
    * `source myvenv/bin/activate`
    * `pip install --upgrade pip`
    * `pip install ibm-watson pyaudio SpeechRecognition python-dotenv requests openai faster-whisper flask`


# AI Staff Connectorの起動




