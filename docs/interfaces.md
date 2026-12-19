# 通用接口

以下为客户端内部通用接口的签名抽象，不包含服务端协议、地址或凭证。

## 对话模型 `AiClient`

```java
AiClient(SettingsStore settings)
String chat(String system, String user);
String endpoint();
String brief(String text);
String readAll(InputStream in);
```

## 图片模型 `ImageClient`

```java
ImageClient(SettingsStore settings)
byte[] generate(String prompt);
byte[] edit(byte[] image, String prompt, String model);
byte[] generateFree(String prompt, String model);
String endpoint();
String editEndpoint();
String parseResponse(String body);
```

## 进度回调

```java
interface ProgressListener {
    void onProgress(String message);
}
```

## 服务商配置

```java
// AiProviders
String[] names();
List<String> modelUrls(String name);
String normalizeUrl(String url);
int findIndex(String name);

// ImageProviders
// Provider: name / note / url / models
```

## 设置存储 `SettingsStore`

仅保存在本机 `SharedPreferences`，配置项包括：

- AI 接口地址、API Key、模型、提示词、思考强度
- 图片接口地址、API Key、模型

只描述配置项，不包含默认地址或任何密钥。
