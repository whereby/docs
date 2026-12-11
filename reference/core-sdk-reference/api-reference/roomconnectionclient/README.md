# RoomConnectionClient

```jsx
const roomConnection = client.getRoomConnection()
```

RoomConnectionClient manages entire room connection. It exposes state subscriptions and provides actions to manage and observe remoteParticipants and in room actions. Room connection s retrieved from the WherebyClient.

## Utilities

| Method     | Returns               | Description                                |
| ---------- | --------------------- | ------------------------------------------ |
| `getState` | `RoomConnectionState` | Returns the entire room connection state   |
| `destroy`  | `void`                | Destroy the RoomConnectionClient instance. |

## State Subscriptions

All subscribe methods follow this format:

* Call signature: `subscribeX(callback: (payload: T) => void: () => void`
* Contract: Invokes a callback on initial subscription and whenever the state changes.
* Returns: an unsubscribe function

### Methods

<table><thead><tr><th width="266.87677001953125">Method</th><th width="423.48443603515625">Payload Type</th><th>Description</th></tr></thead><tbody><tr><td><code>subscribeToChatMessages</code></td><td><a href="../../types/roomconnection-types.md#chatmessage"><code>ChatMessage</code></a><code>[]</code></td><td>Emits chat messages from remote participants</td></tr><tr><td><code>subscribeToCloudRecording</code></td><td><a href="../../types/roomconnection-types.md#screenshare"><code>CloudRecordingState</code></a> <code>| undefined</code></td><td>Emits cloud recording status</td></tr><tr><td><code>subscribeToBreakoutConfig</code></td><td><a href="../../types/roomconnection-types.md#breakout"><code>BreakoutState</code></a></td><td>Emits breakout config</td></tr><tr><td><code>subscribeToConnectionStatus</code></td><td><a href="../../types/roomconnection-types.md#connectionstatus-less-than-string-greater-than"><code>ConnectionStatus</code></a></td><td>Emits the connection status</td></tr><tr><td><code>subscribeToKnockResponses</code></td><td><a href="../../types/roomconnection-types.md#knockresponse-less-than-object-greater-than"><code>KnockResponse</code></a><code>[]</code></td><td>Emits every message the host has sent during the current knock, oldest first, whenever the list changes. Only emits on changes, not on initial subscription. Read the current value from <code>getState().knockResponses</code>. See <a href="#knock-responses">Knock responses</a></td></tr><tr><td><code>subscribeToJoinStage</code></td><td><a href="../../types/roomconnection-types.md#joinroomstage"><code>JoinRoomStage</code></a> <code>| null</code></td><td>Emits the step <code>joinRoom()</code> is waiting on whenever it changes, or <code>null</code> when no join is in progress. Only emits on changes, not on initial subscription. Read the current value from <code>getState().joinStage</code>. See <a href="#join-stage">Join stage</a></td></tr><tr><td><code>subscribeToLiveStream</code></td><td><code>{ status: "streaming" } | undefined</code></td><td>Emits streaming status</td></tr><tr><td><code>subscribeToLiveCaptions</code></td><td><a href="../../types/roomconnection-types.md#screenshare-2"><code>LiveCaptionsState</code></a> <code>| undefined</code></td><td>Emits live captions status</td></tr><tr><td><code>subscribeToLiveTranscription</code></td><td><a href="../../types/roomconnection-types.md#screenshare-1"><code>LiveTranscriptionState</code></a> <code>| undefined</code></td><td>Emits live transcription status</td></tr><tr><td><code>subscribeToLocalScreenshare</code></td><td><a href="../../types/roomconnection-types.md#clientview"><code>LocalScreenshareState</code></a> <code>| undefined</code></td><td>Emits local screenshare status</td></tr><tr><td><code>subscribeToLocalParticipant</code></td><td><a href="../../types/roomconnection-types.md#localparticipantstate-less-than-object-greater-than"><code>LocalParticipantState</code></a></td><td>Emits local participant state</td></tr><tr><td><code>subscribeToRemoteParticipants</code></td><td><a href="../../types/roomconnection-types.md#remoteparticipantstate-less-than-object-greater-than"><code>RemoteParticipantState</code></a><code>[]</code></td><td>Emits the remote participant state</td></tr><tr><td><code>subscribeToScreenshares</code></td><td><a href="../../types/roomconnection-types.md#screenshare-2"><code>ScreenshareState</code></a><code>[]</code></td><td>Emits screenshare state</td></tr><tr><td><code>subscribeToWaitingParticipants</code></td><td><a href="../../types/roomconnection-types.md#waitingparticipantstate-less-than-object-greater-than"><code>WaitingParticipantState</code></a><code>[]</code></td><td>Emits waiting participants</td></tr><tr><td><code>subscribeToSpotlightedParticipants</code></td><td><a href="../../types/roomconnection-types.md#clientview"><code>ClientView</code></a><code>[]</code></td><td>Emits spotlighted participants</td></tr><tr><td><code>subscribeToAudioOnlyMode</code></td><td><code>boolean</code></td><td>Emits <code>true</code> when audio-only mode is enabled and <code>false</code> when it is disabled. Only emits on changes, not on initial subscription. Read the current value from <code>getState().isAudioOnlyModeEnabled</code></td></tr><tr><td><code>subscribeToRemoteParticipantQualityReport</code></td><td><a href="../../types/roomconnection-types.md#remoteparticipantqualityreport"><code>RemoteParticipantQualityReport</code></a></td><td>Emits the call quality report for remote participants whenever it changes. Only emits on changes, not on initial subscription. Read the current value from <code>getState().remoteParticipantQualityReport</code>. See <a href="./#remote-participant-call-quality">Remote participant call quality</a></td></tr><tr><td><code>subscribeToLocalParticipantQualityReport</code></td><td><a href="../../types/roomconnection-types.md#localparticipantqualityreport"><code>LocalParticipantQualityReport</code></a></td><td>Emits the call quality report for the local participant whenever it changes. Only emits on changes, not on initial subscription. Read the current value from <code>getState().localParticipantQualityReport</code>. See <a href="#local-participant-call-quality">Local participant call quality</a></td></tr><tr><td><code>subscribeToRoomSessionId</code></td><td><code>string | null</code></td><td>Emits<br>the ID of the room's current session whenever it changes, or null when the<br>session ends. A new session starts when a second participant joins and ends<br>when everyone has left. All participants in the same session see the same ID.<br>Only emits on changes, not on initial subscription. Read the current value<br>from <code>getState().roomSessionId</code></td></tr></tbody></table>

{% hint style="info" %}
To show the messages a host sends while you knock, use `subscribeToKnockResponses`. The message that comes with a rejection isn't in that list: read `knockResponse` from `getState()` when `subscribeToConnectionStatus` reports `knock_rejected`. See [Knock responses](#knock-responses).
{% endhint %}

## Actions

<table><thead><tr><th width="198.86848958333331">Method</th><th width="146.5767822265625">Parameters</th><th>Returns</th><th>Description</th></tr></thead><tbody><tr><td><code>joinRoom</code></td><td></td><td><code>Promise&#x3C;</code><a href="../../types/roomconnection-types.md#roomjoinedsuccess-less-than-object-greater-than"><code>RoomJoinedSuccess</code></a><code>></code></td><td>Join the room specified in WherebyClientOptions. Rejects if the room can't be joined, with a <a href="../../types/roomconnection-types.md#joinroomerrornames"><code>JoinRoomErrorNames</code></a> value or an error from the server. See <a href="#join-errors">Join errors</a></td></tr><tr><td><a data-footnote-ref href="#user-content-fn-1"><code>knock</code></a></td><td></td><td><code>void</code></td><td>Let the room host know that the local participant is waiting and wants to join</td></tr><tr><td><code>cancelKnock</code></td><td></td><td><code>void</code></td><td>Cancel the knock request and leave the waiting room. Works while you wait for the host (<code>knocking</code>) and while the host has put you on hold (<code>knock_on_hold</code>)</td></tr><tr><td><code>setDisplayName</code></td><td><code>(displayName: string)</code></td><td><code>void</code></td><td>Change your display name</td></tr><tr><td><code>sendChatMessage</code></td><td><code>(text: string, parentId?: string, isBroadcast?: boolean, mentions?: ChatMessageMention[])</code></td><td><code>void</code></td><td><p>Send a chat message to the room.</p><p>If <code>parentId</code> is provided and matches the <code>id</code> of a previously received chat message then the chat message will be sent as a <em>reply</em> to the original chat message.</p><p>If <code>isBroadcast</code> is <code>true</code> during a breakout session, the chat message goes to every breakout group instead of only yours.</p><p><code>mentions</code> lists the participants the chat message mentions. See <a href="#chat-mentions">Chat mentions</a>.</p></td></tr><tr><td><code>removeChatMessage</code></td><td><code>(id: string, sig?: string | null)</code></td><td><code>void</code></td><td><p>Mark a chat message with <code>removed: true</code> in the rooms state's <code>chatMessages</code>.</p><p>To remove a chat message, a <code>sig</code> provided in a previously sent ChatMessage must be included.</p><p>Hosts can remove any chat message without needing to send any <code>sig.</code></p></td></tr><tr><td><code>toggleCamera</code></td><td><code>(enabled?: boolean)</code></td><td><code>void</code></td><td>Change the state of your camera</td></tr><tr><td><code>toggleMicrophone</code></td><td><code>(enabled?: boolean)</code></td><td><code>void</code></td><td>Change the state of your microphone</td></tr><tr><td><code>toggleHdMode</code></td><td><code>(enabled?: boolean)</code></td><td><code>void</code></td><td>Enables / disables high-definition (hd) video mode. Default: <code>true</code></td></tr><tr><td><code>toggleLowDataMode</code></td><td><code>(enabled?: boolean)</code></td><td><code>void</code></td><td>Change the state of low data mode</td></tr><tr><td><code>toggleAudioOnlyMode</code></td><td><code>(enabled?: boolean, options?:</code> <a href="../../types/roomconnection-types.md#toggleaudioonlymodeoptions"><code>ToggleAudioOnlyModeOptions</code></a><code>)</code></td><td><code>void</code></td><td>Enables / disables audio-only mode. While enabled, all incoming video is paused and only audio is received. Omitting <code>enabled</code> toggles the current state. See <a href="./#audio-only-mode">Audio-only mode</a></td></tr><tr><td><code>toggleWidescreenMode</code></td><td><code>(enabled?: boolean)</code></td><td><code>void</code></td><td>Enables / disables widescreen video mode. Default: <code>true</code></td></tr><tr><td><code>toggleRaiseHand</code></td><td><code>(enabled?: boolean)</code></td><td><code>void</code></td><td>Toggle raising and lowering your hand in the meeting. Anyone who can use the <code>askToSpeak</code> host action, such as a host, can acknowledge your request with it.</td></tr><tr><td><code>startScreenshare</code></td><td></td><td><code>void</code></td><td>Start screen share</td></tr><tr><td><code>stopScreenshare</code></td><td></td><td><code>void</code></td><td>Stop screen share</td></tr><tr><td><code>leaveRoom</code></td><td></td><td><code>void</code></td><td>Leave the room</td></tr><tr><td><code>joinBreakoutGroup</code></td><td><code>(group: string)</code></td><td><code>void</code></td><td>Join a breakout group.</td></tr><tr><td><code>joinBreakoutMainRoom</code></td><td></td><td><code>void</code></td><td>Join the main room in a breakout session.</td></tr><tr><td><code>switchCameraEffect</code></td><td><code>(effectId: string)</code></td><td><code>void</code></td><td>Enable a camera effect.</td></tr><tr><td><code>clearCameraEffect</code></td><td></td><td><code>void</code></td><td>Disable a camera effect.</td></tr><tr><td><code>enableAudioDenoiser</code></td><td></td><td><code>void</code></td><td>Enable noise suppression on the local microphone stream. Automatically re-applied if the microphone device is later switched. Use <code>isAudioDenoiserSupported()</code> to check browser support first.</td></tr><tr><td><code>disableAudioDenoiser</code></td><td></td><td><code>void</code></td><td>Disable noise suppression on the local microphone stream.</td></tr><tr><td><code>startLiveCaptions</code></td><td></td><td><code>void</code></td><td>Start live captions for local participant only (if enabled for room)</td></tr><tr><td><code>stopLiveCaptions</code></td><td></td><td><code>void</code></td><td>Stop live captions for local participant only (if enabled for room)</td></tr></tbody></table>

### Join stage

`joinStage` in the room connection state is the step `joinRoom()` is waiting on, such as `"organization"` or `"signal_connect"`, or `null` when no join is in progress. Use it to show users what a slow join is waiting for, or to give up on a join that stalls. See [`JoinRoomStage`](../../types/roomconnection-types.md#joinroomstage) for the stages.

The SDK has no join timeout of its own. To add one, start a timer when the stage changes, and call `leaveRoom()` when it runs out. `joinRoom()` then rejects with `"join_cancelled"`, and the stage you gave up on tells you which step stalled.

```javascript
import { WherebyClient } from "@whereby.com/core";

const client = new WherebyClient();
const roomConnection = client.getRoomConnection();

// Give up when the join stays on one stage for 15 seconds
let stalledStage = null;
let timer;
const unsubscribe = roomConnection.subscribeToJoinStage((joinStage) => {
    clearTimeout(timer);
    if (!joinStage) return;

    timer = setTimeout(() => {
        stalledStage = joinStage;
        roomConnection.leaveRoom();
    }, 15000);
});

try {
    await roomConnection.joinRoom();
} catch (error) {
    if (error === "join_cancelled" && stalledStage) {
        console.error(`Gave up joining the room, stalled at ${stalledStage}`);
    }
} finally {
    clearTimeout(timer);
    unsubscribe();
}
```

You can also read the stage with `getState().joinStage`, or listen for the `connection:join-stage-changed` event (`CONNECTION_JOIN_STAGE_CHANGED`).

{% hint style="info" %}
`joinStage` is `null` before `joinRoom()` is called, once the room is joined, after the join fails or is left, and while knocking on a locked room, so a timer like the one above doesn't run while a participant waits for a host. If the connection drops during a join, `joinStage` keeps reporting the stage. Rejoining after a dropped connection doesn't count as a join, so `joinStage` stays `null` while the SDK reconnects.
{% endhint %}

### Knock responses

When you knock on a locked room, the host can put you on hold with a message, and can do that more than once. `knockResponses` in the room connection state lists every message the host sent during the current knock, oldest first. If the host sends the same message twice, it's in the list twice, so a repeated message shows up as a new entry. `knockResponse` still holds the latest response, as before.

* A hold without a message adds nothing to the list.
* A rejection message isn't added, because a rejection ends the knock. Read it from `knockResponse` when the connection status is `knock_rejected`.
* The list clears when the knock ends: the host lets you in or rejects you, or you call `cancelKnock()`. It also clears when the signal connection drops, because you have to knock again after that. A new knock starts with an empty list.

```javascript
import { WherebyClient } from "@whereby.com/core";

const client = new WherebyClient();
const roomConnection = client.getRoomConnection();

roomConnection.subscribeToKnockResponses((knockResponses) => {
    for (const { message, sender } of knockResponses) {
        console.log(`${sender?.displayName ?? "Host"}: ${message}`);
    }
});

roomConnection.subscribeToConnectionStatus((status) => {
    if (status === "knock_rejected") {
        const { knockResponse } = roomConnection.getState();
        console.log(`Rejected${knockResponse?.message ? `: ${knockResponse.message}` : ""}`);
    }
});

roomConnection.knock();
```

`cancelKnock()` works both while you wait for an answer and while you're on hold, so you can offer a cancel button for the whole time someone is in the waiting room.

### Join errors

`joinRoom()` rejects with a string when the room can't be joined:

| Error                                           | When                                                                                                                        |
| ----------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| `"organization_fetch_failed"`                   | The organization the room belongs to couldn't be fetched                                                                    |
| `"join_cancelled"`                              | The room was left (`leaveRoom()`, `destroy()`, or being kicked), or `joinRoom()` was called again, before the join finished |
| An error from the server, such as `"room_full"` | The server refused the join                                                                                                 |

If no room URL was set, `joinRoom()` rejects with an `Error` instead. The [`JoinRoomErrorNames`](../../types/roomconnection-types.md#joinroomerrornames) type lists the errors the SDK rejects with itself.

{% hint style="info" %}
When `joinRoom()` is called again before an earlier join finishes, the earlier promise rejects with `"join_cancelled"` and the new join carries on. The `"join_cancelled"` rejection isn't reported as unhandled, so an app that leaves without awaiting the join, for example on unmount, doesn't need to catch it.
{% endhint %}

### Why you were removed

When you're removed from the room, the connection status becomes `"kicked"` and `kickReason` in the room connection state says why:

* `"end-meeting"`: someone ended the meeting for everyone with `endMeeting()`.
* `"kick"`: someone removed you with `kickParticipant()`.

The server sends other reasons too, such as `"time-limit"` and `"concurrency-controls"`, so handle values you don't expect. See [`KickReason`](../../types/roomconnection-types.md#kickreason). `kickReason` is `null` until you're removed, and when the server sent no reason. It stays set after you're disconnected, and is cleared when you join again.

```javascript
roomConnection.subscribeToConnectionStatus((status) => {
    if (status !== "kicked") return;

    const { kickReason } = roomConnection.getState();
    if (kickReason === "end-meeting") {
        showMessage("The meeting has ended");
    } else if (kickReason === "kick") {
        showMessage("You were removed from the meeting");
    } else {
        showMessage("You were disconnected from the meeting");
    }
});
```

### Room integrations

`startRoomIntegration`, `stopRoomIntegration` and `updateRoomIntegrationProps` share YouTube videos and Miro boards with the room. See [Room Integrations](room-integrations.md).

### Chat mentions

To mention participants in a chat message, pass them as the 4th argument of `sendChatMessage`. A mention is a [`ChatMessageMention`](../../types/roomconnection-types.md#chatmessagemention), `{ clientId, displayName }`, where `clientId` is the participant's `id`. Also write each mention in `text` as `@displayName`. Whereby's room app finds and highlights mentions by that text, so mentions work both ways between your app and the room app.

```javascript
const roomConnection = client.getRoomConnection();
const { remoteParticipants } = roomConnection.getState();

const text = "@Frank can you share your screen?";
const mentions = remoteParticipants
    .filter((p) => p.displayName && text.includes(`@${p.displayName}`))
    .map((p) => ({ clientId: p.id, displayName: p.displayName }));

roomConnection.sendChatMessage(text, undefined, undefined, mentions);
```

Only `clientId` and `displayName` are sent, so a mention object can carry other fields. A mention without a string `clientId` or `displayName` throws a `TypeError`, and the SDK doesn't send the chat message. Participants have an `id`, not a `clientId`, so build each mention as above rather than passing a participant.

Received chat messages keep their `mentions`. The server passes them on without checking them, so the SDK drops malformed entries and strips any fields other than `clientId` and `displayName`. `mentions` is left out when there are none. Each message in `chatMessages` also has `mentionsLocalParticipant`, which is `true` when one of its mentions has your `clientId`. Use it to highlight messages that mention you:

```javascript
roomConnection.subscribeToChatMessages((messages) => {
    const mentioningMe = messages.filter((m) => m.mentionsLocalParticipant && !m.removed);
    // ...
});
```

{% hint style="info" %}
A participant's `clientId` changes when they leave and rejoin. A mention made before that won't match them afterwards, so `mentionsLocalParticipant` is `false` for it.
{% endhint %}

### Audio-only mode

Audio-only mode pauses all incoming video and keeps audio flowing. It matches the "Disable videos" option in the standard Whereby app. Your own camera stays on unless you pass `autoDisableLocalCamera: true`, and it is not turned back on when you disable audio-only mode.

```javascript
import { WherebyClient } from "@whereby.com/core";

const client = new WherebyClient();
const roomConnection = client.getRoomConnection();

// enable audio-only mode (pauses all incoming video) with...
roomConnection.toggleAudioOnlyMode(true);
// or, optionally also turn off the local camera when enabling...
roomConnection.toggleAudioOnlyMode(true, { autoDisableLocalCamera: true });

// later, disable audio-only mode with...
roomConnection.toggleAudioOnlyMode(false);
// or, toggle the current state by omitting the argument...
roomConnection.toggleAudioOnlyMode();

// get notified whenever audio-only mode changes...
roomConnection.subscribeToAudioOnlyMode((isEnabled) => {
    console.log("Audio-only mode enabled:", isEnabled); // true or false
});
```

{% hint style="info" %}
Audio-only mode only affects what you receive. Other participants are not told when you turn it on.
{% endhint %}

### Remote participant call quality

The remote participant quality report gives each remote participant in the room a call quality level of `"ok"`, `"warning"` or `"critical"`. Use it to show a connection quality indicator next to each participant.

```javascript
import { WherebyClient } from "@whereby.com/core";

const client = new WherebyClient();
const roomConnection = client.getRoomConnection();

// Called whenever the report changes. The report is keyed by clientId, with one
// entry for each remote participant in the room (the local participant isn't included).
// It is {} until the first scores arrive, and goes back to {} after leaving.
const unsubscribe = roomConnection.subscribeToRemoteParticipantQualityReport((remoteParticipantQualityReport) => {
    Object.entries(remoteParticipantQualityReport).forEach(([clientId, { quality }]) => {
        // quality is "ok", "warning" or "critical": the worse of the participant's video and audio quality
        console.log(`Call quality status for participant[${clientId}]: ${quality}`);
    });
});

// read the current report at any time...
console.log(roomConnection.getState().remoteParticipantQualityReport);

// stop receiving updates
unsubscribe();
```

{% hint style="info" %}
The report reflects the quality of the media you receive from each remote participant. It is empty (`{}`) until the first quality scores arrive after joining a room, and is reset to empty after leaving.
{% endhint %}

### Local participant call quality

The local participant quality report gives the local participant (you) a call quality level of `"ok"`, `"warning"` or `"critical"`, and a separate CPU level for the local device. Use it to warn users when their own connection or device is struggling.

```javascript
import { WherebyClient } from "@whereby.com/core";

const client = new WherebyClient();
const roomConnection = client.getRoomConnection();

// Called whenever the report changes.
const unsubscribe = roomConnection.subscribeToLocalParticipantQualityReport((localParticipantQualityReport) => {
    console.log(`Call quality status for local client: ${localParticipantQualityReport.quality}`);
    // `cpu` is left out when the browser can't measure CPU pressure (no Compute Pressure API)
    console.log(`CPU status for local client: ${localParticipantQualityReport.cpu ?? "unsupported"}`);
});

// read the current report at any time...
console.log(roomConnection.getState().localParticipantQualityReport);

// stop receiving updates
unsubscribe();
```

`quality` is the worse of the local participant's video and audio quality. `cpu` reflects CPU pressure on the local device, and does not affect `quality`.

{% hint style="info" %}
The report is empty (`{}`) until the first quality score arrives after joining a room, and is reset to empty after leaving. `cpu` is only included in browsers that support the [Compute Pressure API](https://developer.mozilla.org/en-US/docs/Web/API/Compute_Pressure_API) (currently Chromium-based browsers), so a missing `cpu` means it isn't measured, not that it's `"ok"`.
{% endhint %}

## Host actions

These actions are for hosts, and for the other roles the server allows them for. Before sending one, the SDK checks the local participant's `roleName` against [Who can use host actions](#who-can-use-host-actions). If the role isn't allowed, it logs a warning and sends nothing. A participant joins as `host` with a valid host `roomKey` in the [`RoomConnectionOptions`](https://docs.whereby.com/reference/react-hooks-reference/types#roomconnectionoptions-less-than-object-greater-than). A participant logged in as the room's owner joins as `owner`, even with a host room key.

| Method                       | Parameters                                   | Returns | Description                                                                                                                                                                                                                                                                                                                                  |
| ---------------------------- | -------------------------------------------- | ------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `lockRoom`                   | `(locked: boolean)`                          | `void`  | Lock (`true`) or unlock (`false`) the current room                                                                                                                                                                                                                                                                                           |
| `acceptWaitingParticipant`   | `(participantId: string)`                    | `void`  | Accept waiting participant                                                                                                                                                                                                                                                                                                                   |
| `holdWaitingParticipant`     | `(participantId: string, response?: string)` | `void`  | <p>Put a waiting participant on hold, optionally with a message explaining why.<br><br>They stay in the waiting room and in the <code>waitingParticipants</code> list, so they can be accepted or rejected later. Their connection status becomes <code>knock_on_hold</code> and the message reaches them as <code>knockResponse</code>, and is added to <code>knockResponses</code>. Each hold with a message adds an entry, so you can send several.</p> |
| `rejectWaitingParticipant`   | `(participantId: string, response?: string)` | `void`  | Reject a waiting participant, optionally with a message.                                                                                                                                                                                                                                                                                     |
| `askToSpeak`                 | `(participantId: string)`                    | `void`  | <p>Ask the specified remote participant to unmute their microphone and speak in the meeting.</p><p>This is typically useful in response to a <code>toggleRaiseHand</code> request from a participant in the meeting.</p>                                                                                                                     |
| `askToTurnOnCamera`          | `(participantId: string)`                    | `void`  | Ask a participant to turn on their camera                                                                                                                                                                                                                                                                                                    |
| `askToTurnOnScreenshare`     | `(participantId: string)`                    | `void`  | Ask a participant to start screen sharing                                                                                                                                                                                                                                                                                                    |
| `muteParticipants`           | `(participantIds: string[])`                 | `void`  | Mute the specified remote participants                                                                                                                                                                                                                                                                                                       |
| `turnOffParticipantCameras`  | `(participantIds: string[])`                 | `void`  | Turn off the camera of the specificed remote participants                                                                                                                                                                                                                                                                                    |
| `stopParticipantScreenshare` | `(participantId: string)`                    | `void`  | Stop a participants screen share in the meeting                                                                                                                                                                                                                                                                                              |
| `kickParticipant`            | `(participantId: string)`                    | `void`  | Remove the specified remote participant from the meeting                                                                                                                                                                                                                                                                                     |
| `spotlightParticipant`       | `(clientViewId: string)`                     | `void`  | <p>Put a spotlight on a participant's camera or screenshare.</p><p>Pass the client view id (<code>ClientView.id</code>): the participant's id for their camera, <code>pres-&#x3C;participantId></code> for a remote participant's screenshare, or <code>local-screenshare</code> for your own screenshare.</p><p>When used in combination with the video grid, the spotlighted participant will move to the presentation stage, and their video cell will be bigger.</p> |
| `removeSpotlight`            | `(clientViewId: string)`                     | `void`  | <p>Remove the spotlight from a participant's camera or screenshare. Takes the same client view id as <code>spotlightParticipant</code>.</p><p>Anyone can remove the spotlight from their own camera or screenshare. Removing it from someone else's needs a role that can spotlight.</p> |
| `startCloudRecording`        |                                              | `void`  | Start cloud recording                                                                                                                                                                                                                                                                                                                        |
| `stopCloudRecording`         |                                              | `void`  | Stop cloud recording                                                                                                                                                                                                                                                                                                                         |
| `startLiveTranscription`     |                                              | `void`  | Start live transcription (if enabled for room)                                                                                                                                                                                                                                                                                               |
| `stopLiveTranscription`      |                                              | `void`  | Stop live transcription (if enabled for room)                                                                                                                                                                                                                                                                                                |
| `endMeeting`                 | `(stayBehind?: boolean)`                     | `void`  | <p>End the meeting for <em>all</em> remote participants.</p><p>If <code>stayBehind</code> is not provided or is not <code>true</code>, then the local participant will also leave the room</p>                                                                                                                                               |

### Who can use host actions

The SDK allows each action for the roles below, which are the roles the server allows it for. Until the room is joined, it uses the roles for a claimed room. A room is claimed when it belongs to an organization, as rooms created with the Whereby Embedded API do.

| Action                                                       | Methods                                                                                                                         | Claimed room | Unclaimed room                 |
| ------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------- | ------------ | ------------------------------ |
| Remove a participant, end the meeting                        | `kickParticipant`, `endMeeting`                                                                                                 | `owner`, `member`, `host`, `assistant` | Same                           |
| Ask to turn camera, microphone or screenshare on or off, ask to speak | `askToSpeak`, `askToTurnOnCamera`, `askToTurnOnScreenshare`, `muteParticipants`, `turnOffParticipantCameras`, `stopParticipantScreenshare` | `owner`, `member`, `host`, `assistant` | Same                           |
| Spotlight                                                    | `spotlightParticipant`, `removeSpotlight` (except on your own camera or screenshare), `broadcastToGroups`, `stopBroadcastToGroups`, and `swapSpotlightOrder` on [`GridClient`](../gridclient.md) | `owner`, `member`, `host`, `assistant` | Same                           |
| Stop a room integration someone else started                 | `stopRoomIntegration` (see [Room Integrations](room-integrations.md)) | `owner`, `host`, `assistant` | Same                           |
| Lock the room, manage breakout groups                        | `lockRoom`, the [breakout host actions](#breakout-host-actions) except `broadcastToGroups` and `stopBroadcastToGroups` | `owner`, `member`, `host`, `assistant` | `visitor`, `granted_visitor` |

The server can still refuse an action the SDK allows, for example when the room's plan or organization doesn't support it. The SDK doesn't check the role for the waiting room, cloud recording and live transcription actions, and leaves those to the server.

### Breakout host actions

These need a role that can manage breakout groups (see [Who can use host actions](#who-can-use-host-actions)) _and_ a group (SFU) room. `broadcastToGroups` and `stopBroadcastToGroups` spotlight the participant, so they need a role that can spotlight instead. Check `isAvailable` on the `BreakoutState` before offering breakout controls, and read `error` if an action was refused.

| Method                            | Parameters                                      | Description                                                                                                                                                                                                                                        |
| --------------------------------- | ----------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `startBreakoutSession`            | `(options: StartBreakoutSessionOptions)`        | Start a breakout session with the given groups, optional participant assignments and session settings                                                                                                                                              |
| `updateBreakoutSession`           | `(options: UpdateBreakoutSessionOptions)`       | Update groups, assignments and/or settings, before or during a session. Only the fields you pass are changed                                                                                                                                       |
| `stopBreakoutSession`             |                                                 | End the session and return participants to the main room                                                                                                                                                                                           |
| `assignBreakoutParticipants`      | `(assignments: { [clientId: string]: string })` | <p>Assign participants to groups, as a map of <code>clientId → groupId</code>.<br><br>Merged with the current assignments: participants you leave out keep theirs, and an empty <code>groupId</code> unassigns one.</p>                            |
| `assignAllBreakoutParticipants`   |                                                 | Randomly distribute all remote participants evenly across the groups                                                                                                                                                                               |
| `unassignAllBreakoutParticipants` |                                                 | Clear every group assignment                                                                                                                                                                                                                       |
| `shuffleBreakoutParticipants`     |                                                 | Re-distribute the already-assigned participants randomly. Unassigned participants are left out                                                                                                                                                     |
| `extendBreakoutTimer`             | `(seconds?: number)`                            | Add time to the running timer. Defaults to 60 seconds                                                                                                                                                                                              |
| `stopBreakoutTimer`               |                                                 | Turn the timer off without ending the session                                                                                                                                                                                                      |
| `broadcastToGroups`               | `(participantId: string)`                       | <p>Broadcast a main-room participant into every breakout group, for announcements that should reach all groups at once.<br><br>This spotlights the participant; participants inside a group see them in <code>broadcastingParticipants</code>.</p> |
| `stopBroadcastToGroups`           | `(participantId: string)`                       | Stop broadcasting the participant into the groups                                                                                                                                                                                                  |

## Events

`RoomConnectionClient` extends `EventEmitter` . You can listen to lifecycle and state change events directly:

```jsx
import { REMOTE_PARTICIPANTS_CHANGED } from "@whereby.com/core";

const roomConnection = client.getRoomConnection();

function logChatMessage(message: ChatMessage) {
    console.log("New chat message received", message);
}

roomConnection.on(REMOTE_PARTICIPANTS_CHANGED, logChatMessage);
```

#### RoomConnectionEvents

<table><thead><tr><th width="260.01739501953125">Event (constant)</th><th width="188.490478515625">Event name (string)</th><th width="398.95318603515625">Payload</th><th>Emitted when</th></tr></thead><tbody><tr><td><code>BREAKOUT_CONFIG_CHANGED</code></td><td><code>breakout:config-changed</code></td><td><code>config:</code><a href="../../types/roomconnection-types.md#breakout"><code>BreakoutState</code></a></td><td>Breakout config changes</td></tr><tr><td><code>CHAT_NEW_MESSAGE</code></td><td><code>chat:new-message</code></td><td><code>messages:</code> <a href="../../types/roomconnection-types.md#chatmessage"><code>ChatMessage</code></a><code>[]</code></td><td>A new chat message is received</td></tr><tr><td><code>CLOUD_RECORDING_STATUS_CHANGED</code></td><td><code>cloud-recording:status-changed</code></td><td><code>{ status: "requested" | "recording" | "error" }, startedAt?: string, error?: string } | undefined</code></td><td>Cloud recording is started or stopped</td></tr><tr><td><code>CONNECTION_STATUS_CHANGED</code></td><td><code>connection:status-changed</code></td><td><code>status:</code> <a href="../../types/roomconnection-types.md#connectionstatus-less-than-string-greater-than"><code>ConnectionStatus</code></a></td><td>There's a change to connection status</td></tr><tr><td><code>CONNECTION_JOIN_STAGE_CHANGED</code></td><td><code>connection:join-stage-changed</code></td><td><code>joinStage:</code> <a href="../../types/roomconnection-types.md#joinroomstage"><code>JoinRoomStage</code></a> <code>| null</code></td><td>The step <code>joinRoom()</code> is waiting on changes, or the join ends</td></tr><tr><td><code>LOCAL_PARTICIPANT_CHANGED</code></td><td><code>local-participant:changed</code></td><td><code>participant?:</code> <a href="../../types/roomconnection-types.md#localparticipantstate-less-than-object-greater-than"><code>LocalParticipantState</code></a></td><td>There's a change to the local participant state</td></tr><tr><td><code>LOCAL_SCREENSHARE_CHANGED</code></td><td><code>local-screenshare:state-changed</code></td><td><code>status:</code> <a href="../../types/roomconnection-types.md#clientview"><code>LocalScreenshareState</code></a></td><td>Local screenshare is started or stopped</td></tr><tr><td><code>LIVE_TRANSCRIPTION_STATUS_CHANGED</code></td><td><code>live-transcription:status-changed</code></td><td><code>status:</code> <a href="../../types/roomconnection-types.md#screenshare-1"><code>LiveTranscriptionState</code></a></td><td>Live transcription is started or stopped</td></tr><tr><td><code>LIVE_CAPTIONS_STATUS_CHANGED</code></td><td><code>live-captions:status-changed</code></td><td><code>status:</code> <a href="../../types/roomconnection-types.md#screenshare-2"><code>LiveCaptionsState</code></a></td><td>Live captions is started or stopped for local participant</td></tr><tr><td><code>AUDIO_ONLY_MODE_CHANGED</code></td><td><code>audio-only-mode:changed</code></td><td><code>isEnabled: boolean</code></td><td>Audio-only mode is enabled or disabled</td></tr><tr><td><code>REMOTE_PARTICIPANT_QUALITY_REPORT_CHANGED</code></td><td><code>remote-participant-quality-report:changed</code></td><td><code>report:</code> <a href="../../types/roomconnection-types.md#remoteparticipantqualityreport"><code>RemoteParticipantQualityReport</code></a></td><td>The call quality of one or more remote participants changes</td></tr><tr><td><code>LOCAL_PARTICIPANT_QUALITY_REPORT_CHANGED</code></td><td><code>local-participant-quality-report:changed</code></td><td><code>report:</code> <a href="../../types/roomconnection-types.md#localparticipantqualityreport"><code>LocalParticipantQualityReport</code></a></td><td>The call quality or CPU level of the local participant changes</td></tr><tr><td><code>REMOTE_PARTICIPANTS_CHANGED</code></td><td><code>remote-participants:changed</code></td><td><code>participants:</code> <a href="../../types/roomconnection-types.md#remoteparticipantstate-less-than-object-greater-than"><code>RemoteParticipantState</code></a><code>[]</code></td><td>There's a change to the remote participant state</td></tr><tr><td><code>SCREENSHARE_STARTED</code></td><td><code>screenshare:started</code></td><td><code>screenshares:</code> <a href="../../types/roomconnection-types.md#screenshare-2"><code>ScreenshareState</code></a><code>[]</code></td><td>Remote screenshare is started or stopped</td></tr><tr><td><code>ROOM_JOINED</code></td><td><code>room:joined</code></td><td><code>room:</code> <a href="../../types/roomconnection-types.md#roomjoinedevent-less-than-object-greater-than"><code>RoomJoinedEvent</code></a></td><td>A client joins the room</td></tr><tr><td><code>ROOM_JOINED_ERROR</code></td><td><code>room:joined:error</code></td><td><code>error: RoomJoinedErrors | string</code></td><td>A client leaves the room</td></tr><tr><td><code>WAITING_PARTICIPANT_JOINED</code></td><td><code>waiting-participant:joined</code></td><td><code>participant:</code> <a href="../../types/roomconnection-types.md#waitingparticipantstate-less-than-object-greater-than"><code>WaitingParticipantState</code></a></td><td>A client joins the waiting room</td></tr><tr><td><code>WAITING_PARTICIPANT_LEFT</code></td><td><code>waiting-participant:left</code></td><td><code>participantId: string</code></td><td>A client leaves the waiting room</td></tr><tr><td><code>SPOTLIGHT_PARTICIPANT_ADDED</code></td><td><code>spotlight:participant-added</code></td><td><code>particpant:</code> <a href="../../types/roomconnection-types.md#clientview"><code>ClientView</code></a></td><td>A client is spotlighted</td></tr><tr><td><code>SPOTLIGHT_PARTICIPANT_REMOVED</code></td><td><code>spotlight:participant-removed</code></td><td><code>participantId: string</code></td><td>A client is removed from the spotlight</td></tr><tr><td><code>STREAMING_STARTED</code></td><td><code>streaming:started</code></td><td><code>streaming:</code> <a href="../../types/roomconnection-types.md#livestreamstate"><code>LiveStreamState</code></a></td><td>Streaming is started</td></tr><tr><td><code>STREAMING_STOPPED</code></td><td><code>streaming:stopped</code></td><td><code>void</code></td><td>Streaming is stopped</td></tr><tr><td><code>ROOM_SESSION_ID_CHANGED</code></td><td><code>room-session-id:changed</code></td><td><code>roomSessionId: string | null</code></td><td>Room session starts or ends</td></tr></tbody></table>

[^1]: `Only needed when the roomConnectionStatus is room_locked`
