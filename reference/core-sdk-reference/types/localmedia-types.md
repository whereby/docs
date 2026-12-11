# LocalMedia Types

## LocalMediaState

| Property                               | Description                                             |
| -------------------------------------- | ------------------------------------------------------- |
| `currentCameraDeviceId?: string`       | ID of the selected camera device                        |
| `currentMicrophoneDeviceId?: string`   | ID of the selected microphone device                    |
| `currentSpeakerDeviceId?: string`      | ID of the selected speaker device                       |
| `cameraDeviceError: unknown`           | If there's an error with the selected camera device     |
| `cameraDevices: MediaDeviceInfo[]`     | List of available camera devices                        |
| `cameraPermission?: DevicePermissionState \| null` | Whether the browser lets the page use a camera (see [`DevicePermissionState`](#devicepermissionstate)). `null` until the browser has answered. Can change at any time, also during a call. See [Camera and microphone permission](../api-reference/localmediaclient.md#camera-and-microphone-permission) |
| `isSettingCameraDevice: boolean`       | True if camera is being set                             |
| `isSettingMicrophoneDevice: boolean`   | True if microphone is being set                         |
| `isStarting: boolean`                  | True if `localMedia` is starting                        |
| `localStream?: MediaStream`            | Local stream of the client                              |
| `microphoneDeviceError: unknown`       | If there's an error with the selected microphone device |
| `microphoneDevices: MediaDeviceInfo[]` | List of available microphone devices                    |
| `microphonePermission?: DevicePermissionState \| null` | Whether the browser lets the page use a microphone (see [`DevicePermissionState`](#devicepermissionstate)). `null` until the browser has answered. Can change at any time, also during a call. See [Camera and microphone permission](../api-reference/localmediaclient.md#camera-and-microphone-permission) |
| `speakerDevices: MediaDeviceInfo[]`    | List of available speaker devices                       |
| `startError: unknown`                  | If there's an error starting local media                |

## DevicePermissionState: <mark style="color:green;">\<string></mark> <a href="#devicepermissionstate" id="devicepermissionstate"></a>

Whether the browser lets the page use a camera or a microphone: `"granted" | "denied" | "prompt"`. Import the type from `@whereby.com/core`.

| Value       | Description                                                                                                                                                                   |
| ----------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `"granted"` | Allowed                                                                                                                                                                       |
| `"denied"`  | Refused                                                                                                                                                                       |
| `"prompt"`  | Not known to be allowed or refused. The browser usually asks when media starts, but not always. See [What browsers can't tell](../api-reference/localmediaclient.md#what-browsers-cant-tell) |
