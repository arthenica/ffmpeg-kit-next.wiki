This page shows how to use `FFmpegKitNext` in a Flutter application after the `ffmpeg_kit_next_flutter` plugin and its native binaries have already been added to the app.

The plugin supports Android, iOS, iPadOS, macOS, Linux and Windows. Android-only APIs are marked below.

## 1. Import the API

Import only the classes your app uses.

```dart
import 'package:ffmpeg_kit_next_flutter/ffmpeg_kit.dart';
import 'package:ffmpeg_kit_next_flutter/ffmpeg_kit_config.dart';
import 'package:ffmpeg_kit_next_flutter/ffprobe_kit.dart';
import 'package:ffmpeg_kit_next_flutter/packages.dart';
```

Most API calls initialize the plugin automatically. If you want to suppress the native load confirmation, initialize before the first FFmpegKit call.

```dart
await FFmpegKitConfig.init(printLoadConfirmation: false);
```

## 2. Execute FFmpeg

`execute` returns a `Future<FFmpegSession>` that completes when the command finishes.

```dart
final session = await FFmpegKit.execute('-i file1.mp4 -c:v mpeg4 file2.mp4');
final returnCode = await session.getReturnCode();

if (ReturnCode.isSuccess(returnCode)) {
  // SUCCESS
} else if (ReturnCode.isCancel(returnCode)) {
  // CANCEL
} else {
  final state = FFmpegKitConfig.sessionStateToString(await session.getState());
  final output = await session.getAllLogsAsString();
  final failStackTrace = await session.getFailStackTrace();

  print('FFmpeg failed with state $state and rc $returnCode.');
  print(output);
  print(failStackTrace);
}
```

For paths, filtergraphs, SAF URLs or user-provided values, prefer argument arrays. They avoid quoting and escaping problems caused by command-string parsing.

```dart
final session = await FFmpegKit.executeWithArguments([
  '-i', inputPath,
  '-vf', 'scale=1280:-2',
  '-c:v', 'mpeg4',
  outputPath,
]);
```

Use `executeAsync` or `executeWithArgumentsAsync` for normal UI flows. The method returns after the native session is scheduled; the complete callback receives the final session.

```dart
final session = await FFmpegKit.executeWithArgumentsAsync([
  '-i', inputPath,
  '-vf', 'scale=1280:-2',
  '-c:v', 'mpeg4',
  outputPath,
], (FFmpegSession completedSession) async {
  final rc = await completedSession.getReturnCode();

  if (ReturnCode.isSuccess(rc)) {
    // SUCCESS
  } else {
    print(await completedSession.getAllLogsAsString());
  }
}, (Log log) {
  print(log.getMessage());
}, (Statistics statistics) {
  print('frame=${statistics.getVideoFrameNumber()} time=${statistics.getTime()} speed=${statistics.getSpeed()}');
});

print('Started FFmpeg session ${session.getSessionId()}.');
```

## 3. Inspect Sessions

Every FFmpeg, FFprobe and media-information execution creates a session.

```dart
final session = await FFmpegKit.executeWithArguments(arguments);

final sessionId = session.getSessionId();
final command = session.getCommand();
final commandArguments = session.getArguments();
final state = await session.getState();
final returnCode = await session.getReturnCode();

final createTime = session.getCreateTime();
final startTime = session.getStartTime();
final endTime = await session.getEndTime();
final duration = await session.getDuration();

final output = await session.getOutput();
final failStackTrace = await session.getFailStackTrace();

final logs = await session.getAllLogs();
final statistics = await session.getAllStatistics();
final lastStatistics = await session.getLastReceivedStatistics();
```

`getLogs()` and `getLogsAsString()` return the log entries already delivered to the session. `getAllLogs()`, `getAllLogsAsString()` and `getAllStatistics()` wait briefly for asynchronous native messages that may still be in transit.

Session history keeps recent sessions. Set the history size before starting heavy batches if you need more or fewer entries.

```dart
await FFmpegKitConfig.setSessionHistorySize(100);

final allSessions = await FFmpegKitConfig.getSessions();
final ffmpegSessions = await FFmpegKitConfig.getFFmpegSessions();
final ffprobeSessions = await FFmpegKitConfig.getFFprobeSessions();
final mediaInformationSessions = await FFmpegKitConfig.getMediaInformationSessions();
final runningSessions = await FFmpegKitConfig.getSessionsByState(SessionState.running);

final lastSession = await FFmpegKitConfig.getLastSession();
final lastCompletedSession = await FFmpegKitConfig.getLastCompletedSession();

if (sessionId != null) {
  await FFmpegKitConfig.deleteSession(sessionId);
}
await FFmpegKitConfig.clearSessions();
```

Use `FFmpegKit.listSessions()` when you only need FFmpeg sessions and `FFprobeKit.listFFprobeSessions()` / `FFprobeKit.listMediaInformationSessions()` for FFprobe-related history.

## 4. Execute FFprobe and Read Media Information

Use `FFprobeKit` for FFprobe commands.

```dart
final session = await FFprobeKit.execute(
  '-hide_banner -v error -show_entries format=duration -of default=noprint_wrappers=1:nokey=1 file1.mp4',
);

if (!ReturnCode.isSuccess(await session.getReturnCode())) {
  print(await session.getOutput());
}
```

Argument-array execution is available for FFprobe as well.

```dart
await FFprobeKit.executeWithArgumentsAsync([
  '-hide_banner',
  '-print_format', 'json',
  '-show_format',
  '-show_streams',
  inputPath,
], (FFprobeSession completedSession) async {
  print(await completedSession.getOutput());
}, (Log log) {
  print(log.getMessage());
});
```

Use `getMediaInformation` when you want parsed format, stream and chapter metadata.

```dart
final mediaSession = await FFprobeKit.getMediaInformation(inputPath);
final information = mediaSession.getMediaInformation();

if (information != null) {
  final duration = information.getDuration();
  final format = information.getFormat();
  final bitrate = information.getBitrate();
  final streamCount = information.getStreams().length;
}
```

Custom media information commands must print FFprobe JSON output.

```dart
final customSession = await FFprobeKit.getMediaInformationFromCommandArguments([
  '-v', 'error',
  '-hide_banner',
  '-print_format', 'json',
  '-show_format',
  '-show_streams',
  '-i', inputPath,
]);
```

Prefer `getMediaInformation(path)` or `getMediaInformationFromCommandArguments(...)` for paths and URLs. If you use `getMediaInformationFromCommand(...)`, quote or escape paths yourself.

## 5. Cancel Running Work

Cancel all running FFmpeg sessions:

```dart
await FFmpegKit.cancel();
```

Cancel one running FFmpeg session:

```dart
await FFmpegKit.cancel(sessionId);
```

You can also cancel through a session object:

```dart
await session.cancel();
```

Cancellation is asynchronous. The session callback is still the right place to observe the final state and return code.

## 6. Permanent Shutdown

`v9.0.1` adds permanent shutdown of the native library. Stop submitting work and stop stream writers before final application teardown:

```dart
final finished = await FFmpegKitConfig.shutdown(5000);
final shutdownStarted = await FFmpegKitConfig.isShutdown();
```

The timeout must be a signed 32-bit integer in milliseconds: `0` does not wait for native work, a positive value bounds the native wait, and a negative value waits indefinitely. A `false` result means work remains; another call can wait longer. `isShutdown()` becomes true as soon as native shutdown starts. Shutdown is permanent, including when it returns `false`.

Shutdown requests FFmpeg cancellation, closes streams and disables redirection. FFprobe/media-information work cannot be cancelled. Plugin callback delivery stops immediately, and in-flight results/output are not guaranteed. Cancel and await any execution/output you need first; new executions return failed sessions without running or invoking completion callbacks. A `true` result does not wait for asynchronous work started by application callbacks or make unloading the plugin safe.

## 7. Use Storage Access Framework URIs on Android

Android `content://` URIs from the system picker cannot be passed directly to FFmpeg. Convert them to `ffkitsaf:` URLs first.

```dart
final uri = await FFmpegKitConfig.selectDocumentForRead('*/*', [
  'image/*',
  'video/*',
  'audio/*',
]);

if (uri != null) {
  final inputUrl = await FFmpegKitConfig.getSafParameterForRead(uri);

  if (inputUrl != null) {
    await FFmpegKit.executeWithArgumentsAsync([
      '-i', inputUrl,
      '-c:v', 'mpeg4',
      outputPath,
    ], (session) async {
      print(await session.getReturnCode());
    });
  }
}
```

Create a write URL with the Android document picker:

```dart
final uri = await FFmpegKitConfig.selectDocumentForWrite('video.mp4', 'video/*');

if (uri != null) {
  final outputUrl = await FFmpegKitConfig.getSafParameterForWrite(uri);

  if (outputUrl != null) {
    await FFmpegKit.executeWithArguments([
      '-i', inputPath,
      '-c:v', 'mpeg4',
      outputUrl,
    ]);
  }
}
```

Use a custom open mode when Android's `ContentResolver.openFileDescriptor` needs one.

```dart
final readWriteUrl = await FFmpegKitConfig.getSafParameter(uri, 'rw');
```

By default, a generated SAF URL is not reusable and is released automatically after the native file descriptor is closed. If you need to use the same URL in more than one command, create it with the reusable flag set to `true` and unregister it yourself after the last command.

```dart
final reusableInputUrl = await FFmpegKitConfig.getSafParameterForRead(uri, true);

if (reusableInputUrl != null) {
  try {
    await FFprobeKit.executeWithArguments([
      '-hide_banner',
      '-show_streams',
      reusableInputUrl,
    ]);

    await FFprobeKit.executeWithArguments([
      '-hide_banner',
      '-show_format',
      reusableInputUrl,
    ]);
  } finally {
    await FFmpegKitConfig.unregisterSafProtocolUrl(reusableInputUrl);
  }
}
```

The SAF picker and SAF URL conversion methods are Android-only.

## 8. Configure Callbacks, Logs and Redirection

Global callbacks apply to all matching sessions. Pass no argument or `null` to disable a callback.

```dart
FFmpegKitConfig.enableFFmpegSessionCompleteCallback((session) async {
  print('FFmpeg session completed: ${session.getSessionId()}');
});

FFmpegKitConfig.enableFFprobeSessionCompleteCallback((session) async {
  print('FFprobe session completed: ${session.getSessionId()}');
});

FFmpegKitConfig.enableMediaInformationSessionCompleteCallback((session) async {
  print('Media information session completed: ${session.getSessionId()}');
});

FFmpegKitConfig.enableLogCallback((log) {
  print(log.getMessage());
});

FFmpegKitConfig.enableStatisticsCallback((statistics) {
  print('time=${statistics.getTime()} size=${statistics.getSize()}');
});
```

Set the active FFmpeg log level when you need more or less native output.

```dart
await FFmpegKitConfig.setLogLevel(Level.avLogInfo);
```

Log and statistics redirection is enabled by default. If you call `FFmpegKitConfig.disableRedirection()`, log callbacks, statistics callbacks and `FFprobeKit.getMediaInformation` methods stop working. Use `enableRedirection()` to turn it back on.

```dart
await FFmpegKitConfig.disableRedirection();
await FFmpegKitConfig.enableRedirection();
```

Flutter also exposes independent switches for log and statistics callback delivery.

```dart
await FFmpegKitConfig.disableLogs();
await FFmpegKitConfig.enableLogs();

await FFmpegKitConfig.disableStatistics();
await FFmpegKitConfig.enableStatistics();
```

Use log redirection strategies to control native console printing when callbacks are or are not registered.

```dart
FFmpegKitConfig.setLogRedirectionStrategy(
  LogRedirectionStrategy.printLogsWhenNoCallbacksDefined,
);
```

For one quiet session, create the session explicitly and execute it through `FFmpegKitConfig`.

```dart
final quietSession = await FFprobeSession.create(
  FFmpegKitConfig.parseArguments(ffprobeCommand),
  (session) async {
    print(await session.getReturnCode());
  },
  null,
  LogRedirectionStrategy.neverPrintLogs,
);

await FFmpegKitConfig.asyncFFprobeExecute(quietSession);
```

Flutter API calls can also be made from Dart isolates. Initialize the plugin in the isolate before issuing FFmpegKit calls when you need to choose the native load-confirmation behavior explicitly.

```dart
await FFmpegKitConfig.init(printLoadConfirmation: false);
final session = await FFmpegKit.execute('-version');
```

## 9. Use Fonts and drawtext

The FFmpeg `drawtext` filter requires native binaries that include `freetype` and `libharfbuzz`. If you want to use font family names through fontconfig, the native binaries must also include `fontconfig`. Without fontconfig, use an explicit `fontfile` path.

```dart
await FFmpegKit.executeWithArguments([
  '-i', inputPath,
  '-vf', "drawtext=fontfile=$fontFilePath:text='Hello':x=20:y=20",
  outputPath,
]);
```

Register platform font directories and custom font-name mappings when fontconfig is available.

```dart
await FFmpegKitConfig.setFontDirectoryList([
  customFontDirectory,
  '/system/fonts',
  '/System/Library/Fonts',
], {
  'MyFontName': 'Doppio One',
});

await FFmpegKit.executeWithArguments([
  '-i', inputPath,
  '-vf', "drawtext=font='MyFontName':text='Hello':x=20:y=20",
  outputPath,
]);
```

Use `setFontDirectory(path)` for a single directory.

## 10. Use FFmpegKit Protocols

`FFmpegKitNext` provides custom protocol helpers for data that is not represented by a normal filesystem path.

- `ffkitsaf:` is used by the Android SAF helpers in section 6.
- `ffkitmem:` is a seekable finite in-memory input/output protocol.
- `ffkitstream:` is a non-seekable memory-backed streaming input/output protocol.

Use `ffkitmem:` for byte-array inputs and outputs.

```dart
final input = await FFmpegKitInputBuffer.fromByteArray(inputBytes, 'jpg');
final output = await FFmpegKitOutputBuffer.create(extension: 'jpg');

await FFmpegKit.executeWithArgumentsAsync([
  '-i', input.getUrl(),
  '-vf', 'scale=640:-2',
  output.getUrl(),
], (session) async {
  try {
    if (ReturnCode.isSuccess(await session.getReturnCode())) {
      final convertedBytes = await output.toByteArray();
      final outputSize = await output.getSize();
      print('Converted ${convertedBytes.length} bytes, stored $outputSize bytes.');
    } else {
      print(await session.getAllLogsAsString());
    }
  } finally {
    await input.close();
    await output.close();
  }
});
```

Use `ffkitstream:` when data is produced or consumed incrementally. Stream reads and writes can wait for native buffers, so do not do heavy stream loops in a performance-sensitive UI path.

```dart
final input = await FFmpegKitStreamInput.create(extension: 'raw');

await FFmpegKit.executeWithArgumentsAsync([
  '-f', 's16le',
  '-ar', '48000',
  '-ac', '2',
  '-i', input.getUrl(),
  outputPath,
], (session) async {
  await input.close();
});

final written = await input.write(pcmChunk, timeoutMs: 5000);
if (written != pcmChunk.length) {
  // Write the remaining bytes before closing the input.
}
await input.closeInput();
```

For streaming output, read until an empty list signals end of stream.

```dart
final output = await FFmpegKitStreamOutput.create(extension: 'raw');

await FFmpegKit.executeWithArgumentsAsync([
  '-i', inputPath,
  '-f', 's16le',
  '-acodec', 'pcm_s16le',
  output.getUrl(),
], (session) async {
  print('Stream output command completed: ${await session.getReturnCode()}');
});

try {
  while (true) {
    final chunk = await output.read(4096);
    if (chunk.isEmpty) {
      break;
    }

    consume(chunk);
  }
} finally {
  await output.close();
}
```

Close every `FFmpegKitInputBuffer`, `FFmpegKitOutputBuffer`, `FFmpegKitStreamInput` and `FFmpegKitStreamOutput` you create.

## 11. Use Named Pipes

Named-pipe helpers are deprecated in `v9.0.1`. Prefer [input/output buffers](FFmpegKit-Memory-Protocol) for finite data or [streams](FFmpegKit-Stream-Protocol) for incremental data. The examples below are retained for existing named-pipe integrations.

Named pipes are useful when FFmpeg should read from or write to a path while another part of the app supplies the bytes.

```dart
final pipe = await FFmpegKitConfig.registerNewFFmpegPipe();
if (pipe == null) {
  throw StateError('Failed to create FFmpeg pipe.');
}

await FFmpegKit.executeWithArgumentsAsync([
  '-i', pipe,
  '-c:v', 'mpeg4',
  outputPath,
], (session) async {
  await FFmpegKitConfig.closeFFmpegPipe(pipe);
});

await FFmpegKitConfig.writeToPipe(inputPath, pipe);
```

Always close pipes with `closeFFmpegPipe` when the command is done.

## 12. Platform and Diagnostic Helpers

Read version and package information when reporting diagnostics.

```dart
final platform = await FFmpegKitConfig.getPlatform();
final ffmpegVersion = await FFmpegKitConfig.getFFmpegVersion();
final ffmpegKitVersion = await FFmpegKitConfig.getVersion();
final buildDate = await FFmpegKitConfig.getBuildDate();
final packageName = await Packages.getPackageName();
final externalLibraries = await Packages.getExternalLibraries();
```

`Packages.getPackageName()` returns the custom package name configured at build time.

Set native environment variables before running the command that needs them.

```dart
await FFmpegKitConfig.setEnvironmentVariable('FFREPORT', 'file=$reportPath');
```

List Android camera IDs supported by FFmpegKit on the current Android device. This method is Android-only.

```dart
final cameraIds = await FFmpegKitConfig.getSupportedCameraIds();
```

Ignore a signal when embedding FFmpegKit in frameworks that also manage signals, such as Unity, Xamarin or other Mono-based runtimes.

```dart
await FFmpegKitConfig.ignoreSignal(Signal.sigXCpu);
```

## 13. Test Application

The Flutter test applications in the [ffmpeg-kit-next-test](https://github.com/arthenica/ffmpeg-kit-next-test) project show complete UI examples for commands, FFprobe, SAF, `ffkitmem`, pipes, fonts, concurrent execution and statistics.
