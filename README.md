# TTSSpeachSDKWSS

A .NET 8 console application that uses Azure Cognitive Services Speech SDK to perform speech recognition.

## Usage

You can run the program by passing all configuration values as command line parameters. The following parameters are supported:

- `--Speech:SubscriptionKey <key>`: Your Azure Speech service subscription key (required if not using AuthorizationToken)
- `--Speech:AuthorizationToken <token>`: Azure Speech service authorization token (optional, alternative to SubscriptionKey)
- `--Speech:Endpoint <endpoint>`: The endpoint URL for your Azure Speech service (required)
- `--Speech:Language <language>`: The language code for speech recognition (optional, default: `en-US`)
- `--Speech:Type <type>`: The type of speech service to use. Supported values:
  - `stt`: Speech-to-Text (default)
  - `tts`: Text-to-Speech (if supported by the endpoint and implementation)
  - `whisper`: Azure OpenAI Whisper Speech-to-Text
- `--Whisper:ApiKey <key>`: Your Azure OpenAI API key (required when not using Entra ID)
- `--Whisper:Endpoint <endpoint>`: Your Azure OpenAI endpoint URL (required when using `whisper` type, e.g., `https://YOUR_RESOURCE_NAME.openai.azure.com/`)
- `--Whisper:Deployment <deployment>`: The Whisper deployment name in Azure OpenAI (optional, default: `whisper`)
- `--Whisper:UseEntraId <true|false>`: Use Entra ID (formerly Azure AD) authentication with DefaultAzureCredential instead of API key (optional, default: `false`)
- `--Whisper:Language <language>`: Language code for transcription (optional, default: auto-detect)
- `--Whisper:Temperature <temperature>`: Temperature for the transcription (optional, default: 0.0, range: 0.0-1.0)
- `--Whisper:Prompt <prompt>`: Optional text to guide the model's style or continue a previous audio segment
- `--Proxy:Host <host>`: Proxy host (optional); use 'localhost' for Fiddler
- `--Proxy:Port <port>`: Proxy port (optional); use '8888' for Fiddler

### Example

```
./TTSSpeachSDKWSS.exe --Speech:SubscriptionKey YOUR_KEY --Speech:Endpoint https://YOUR_REGION.stt.speech.microsoft.com --Speech:Language en-US --Speech:Type stt
```

Or, using an authorization token:

```
./TTSSpeachSDKWSS.exe --Speech:AuthorizationToken YOUR_TOKEN --Speech:Endpoint https://YOUR_REGION.stt.speech.microsoft.com --Speech:Language en-US
```

With proxy settings:

```
./TTSSpeachSDKWSS.exe --Speech:SubscriptionKey YOUR_KEY --Speech:Endpoint https://YOUR_REGION.stt.speech.microsoft.com --Proxy:Host proxy.example.com --Proxy:Port 8080
```

Using OpenAI Whisper with API Key:

```
./TTSSpeachSDKWSS.exe --Speech:Type whisper --Whisper:ApiKey YOUR_AZURE_OPENAI_API_KEY --Whisper:Endpoint https://YOUR_RESOURCE_NAME.openai.azure.com/ --Whisper:Deployment whisper
```

Using OpenAI Whisper with Entra ID (DefaultAzureCredential):

```
./TTSSpeachSDKWSS.exe --Speech:Type whisper --Whisper:Endpoint https://YOUR_RESOURCE_NAME.openai.azure.com/ --Whisper:UseEntraId true --Whisper:Deployment whisper
```

With Whisper language specification:

```
./TTSSpeachSDKWSS.exe --Speech:Type whisper --Whisper:ApiKey YOUR_AZURE_OPENAI_API_KEY --Whisper:Endpoint https://YOUR_RESOURCE_NAME.openai.azure.com/ --Whisper:Language en
```

## Notes
- If both `SubscriptionKey` and `AuthorizationToken` are provided, `AuthorizationToken` takes precedence.
- The endpoint must be a valid Azure Speech endpoint URL (required for `stt` and `tts` modes).
- If no language is specified, the default is `en-US` for Azure Speech services.
- Proxy settings are optional and only needed if your network requires them (not used for Whisper mode).
- The `Speech:Type` option allows you to select between speech-to-text (`stt`), text-to-speech (`tts`), or Azure OpenAI Whisper (`whisper`) modes.
- For Whisper mode, you need an Azure OpenAI resource with a Whisper deployment. The Whisper service supports transcription of audio files in various formats (mp3, mp4, mpeg, mpga, m4a, wav, webm).
- Whisper supports two authentication methods:
  - **API Key**: Provide your Azure OpenAI API key via `Whisper:ApiKey`
  - **Entra ID**: Set `Whisper:UseEntraId` to `true` to use DefaultAzureCredential (supports managed identities, Azure CLI, Visual Studio, etc.)

## Output

### SST (Speech-to-Text)
- The program will prompt you to speak and display recognized text in the console.
- Press any key to stop the recognition session.

### TTS (Text-to-Speech)
- The program will read aloud the text entered in the console.

### Whisper (Azure OpenAI Speech-to-Text)
- The program will prompt you to provide the path to an audio file.
- After providing a valid file path, the program will transcribe the audio and display the text.
- You can continue providing more audio files to transcribe, or type 'exit' to quit.
