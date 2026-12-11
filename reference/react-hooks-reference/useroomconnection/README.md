# useRoomConnection

The `useRoomConnection` hook provides the ability to connect participants in a given room, subscribe to state updates, and perform actions on the connection like toggling the camera or microphone.

`useRoomConnection(roomUrl: string, roomConnectionOptions: RoomConnectionOptions): Object | null`

<table><thead><tr><th width="234">Parameter</th><th width="103">Required</th><th width="275">Type</th><th>Description</th></tr></thead><tbody><tr><td>roomUrl</td><td><span data-gb-custom-inline data-tag="emoji" data-code="2705">✅</span></td><td><code>string</code></td><td>The URL of the Whereby room. Refer to our <a href="https://docs.whereby.com/whereby-rest-api-reference#meetings">REST api reference</a> to learn how to create these.</td></tr><tr><td>roomConnectionOptions</td><td><span data-gb-custom-inline data-tag="emoji" data-code="2705">✅</span></td><td><a href="../types.md#roomconnectionoptions"><code>RoomConnectionOptions</code></a></td><td>Additional options for the room connection</td></tr></tbody></table>

## Return type

The hook returns a `RoomConnectionReference` object with the following properties.

<table><thead><tr><th>Property</th><th width="279.3333333333333">Type</th><th>Description</th></tr></thead><tbody><tr><td>state</td><td><a href="./#state"><code>RoomConnectionState</code></a></td><td>Object representing the state of the room</td></tr><tr><td>actions</td><td><a href="./#actions"><code>RoomConnectionActions</code></a></td><td>Object representing the available actions in the room</td></tr><tr><td>events</td><td><a href="./#events">RoomConnectionEvents</a></td><td>Event emitter that emits in-room events as they are happening</td></tr></tbody></table>

### state

The current state of the room. Use this state to render your custom video experience.

| Property                       | Type                                                                                                | Description                                                                                                                                                                                                                                                                                                      |
| ------------------------------ | --------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| chatMessages                   | [`ChatMessage[]`](../types.md#chatmessage)                                                          | The chat messages which have been sent in the room since connecting                                                                                                                                                                                                                                              |
| cloudRecording                 | [`CloudRecordingState`](../types.md#cloudrecordingstate)`?`                                         | Indicates whether cloud recording is active in the room                                                                                                                                                                                                                                                          |
| connectionStatus               | [`RoomConnectionStatus`](../types.md#roomconnectionstatus)                                          | Overall status of the room connection                                                                                                                                                                                                                                                                            |
| kickReason                     | [`KickReason`](../types.md#kickreason)` \| null`                                                    | Why you were removed from the room when `connectionStatus` is `"kicked"`: `"end-meeting"` or `"kick"`, or another reason the server sends. `null` until you're removed, and cleared when you join again. See [Why you were removed](./#why-you-were-removed) |
| joinStage                      | [`JoinRoomStage`](../types.md#joinroomstage)` \| null`                                              | The step `joinRoom()` is waiting on, or `null` when no join is in progress. See [Join stage](./#join-stage)                                                                                                                                                                                                      |
| localScreenshare               | [<mark style="color:blue;">`LocalScreenshareState`</mark>](../types.md#localscreensharestatus-2)`?` | Indicates whether local screensharing is active in the room                                                                                                                                                                                                                                                      |
| localParticipant               | [`LocalParticipant`](../types.md#localparticipant)`?`                                               | A representation of the local participant in the call (you)                                                                                                                                                                                                                                                      |
| liveTranscription              | [`LiveTranscriptionState`](../types.md#localscreensharestatus)`?`                                   | Indicates whether live transcription is active in the room                                                                                                                                                                                                                                                       |
| liveCaptions                   | [`LiveCaptionsState`](../types.md#localscreensharestatus-1)`?`                                      | Indicates whether live captions is active in the room and provides access to ongoing live caption data                                                                                                                                                                                                           |
| remoteParticipants             | [`RemoteParticipant`](../types.md#remoteparticipant)`[]`                                            | A list of the remote participants in the room                                                                                                                                                                                                                                                                    |
| roomIntegrations               | [`RoomIntegrations`](../types.md#roomintegrations)                                                  | Integrations available in the room, the ones running, and the last error. See [Room Integrations](room-integrations.md)                                                                                                                                                                                          |
| screenshares                   | [`Screenshare`](../types.md#screenshare)`[]`                                                        | List of active screenshares in the room                                                                                                                                                                                                                                                                          |
| liveStream                     | [<mark style="color:blue;">`LiveStreamState`</mark>](../types.md#livestreamstate)`?`                | Set if live stream is enabled for the room                                                                                                                                                                                                                                                                       |
| waitingParticipants            | [`WaitingParticipant`](../types.md#waitingparticipant)`[]`                                          | A list of participants waiting to enter a locked room                                                                                                                                                                                                                                                            |
| spotlightedParticipants        | [ClientView](../types.md#clientview)\[]                                                             | A list of spotlighted participants                                                                                                                                                                                                                                                                               |
| breakout                       | [Breakout](../types.md#breakout)                                                                    | The breakout group state of the room                                                                                                                                                                                                                                                                             |
| isAudioOnlyModeEnabled         | `boolean`                                                                                           | Whether audio-only mode is enabled. See [Audio-only mode](./#audio-only-mode)                                                                                                                                                                                                                                    |
| remoteParticipantQualityReport | [`RemoteParticipantQualityReport`](../types.md#remoteparticipantqualityreport)                      | The call quality of each remote participant, keyed by `clientId`. See [Remote participant call quality](./#remote-participant-call-quality)                                                                                                                                                                      |
| localParticipantQualityReport  | [`LocalParticipantQualityReport`](../types.md#localparticipantqualityreport)                        | The call quality and CPU level of the local participant. See [Local participant call quality](./#local-participant-call-quality)                                                                                                                                                                                 |
| knockResponse                  | `KnockResponse \| null`                                                                             | The host's response to your knock when you were put on hold or rejected. `null` until a response arrives, and it may carry no message, guard on `knockResponse?.message`                                                                                                                                         |
| knockResponses                 | [`KnockResponse`](../types.md#knockresponse-less-than-object-greater-than)`[]`                      | Every message the host sent during the current knock, oldest first. Two identical messages are two entries. Holds without a message and rejection messages aren't added. Clears when the knock ends (let in, rejected or cancelled) and when the signal connection drops                                         |
| roomSessionId                  | `string \| null`                                                                                    | The ID of the room's current session, or `null` when the re is no active session. A new session starts when a second participant joins and ends when e veryone has left. All participants in the same session see the same ID, and it stays the same if you reload and rejoin while others are still in the room |

### actions

The actions property contains a map of functions which can be invoked to perform an action in the room. All these functions are sync and return `void`, and you should rely on the state to render the effect of their invocation.

<table><thead><tr><th width="205.90755208333331">Property</th><th width="324.72265625">Type</th><th>Description</th></tr></thead><tbody><tr><td>joinRoom</td><td><code>() => Promise&#x3C;</code><a href="../../core-sdk-reference/types/roomconnection-types.md#roomjoinedsuccess-less-than-object-greater-than"><code>RoomJoinedSuccess</code></a><code>></code></td><td>Join the room configured in the <a href="./"><code>useRoomConnection</code></a> config. Rejects if the room can't be joined, with a <a href="../types.md#joinroomerrornames"><code>JoinRoomErrorNames</code></a> value or an error from the server. See <a href="./#join-errors">Join errors</a></td></tr><tr><td><a data-footnote-ref href="#user-content-fn-1">knock</a></td><td><code>() => void</code></td><td>Let the room host know that the local participant is waiting and wants to join</td></tr><tr><td>setDisplayName</td><td><code>(displayName: string) => void</code></td><td>Change your display name</td></tr><tr><td>sendChatMessage</td><td><code>(text: string, parentId?: string, isBroadcast?: boolean, mentions?: </code><a href="../types.md#chatmessagemention"><code>ChatMessageMention</code></a><code>[]) => void</code></td><td><p>Send a chat message to the room.</p><p>If <code>parentId</code> is provided and matches the <code>id</code> of a previously received chat message then the chat message will be sent as a <em>reply</em> to the original chat message.</p><p>If <code>isBroadcast</code> is <code>true</code> during a breakout session, the chat message goes to every breakout group instead of only yours.</p><p><code>mentions</code> lists the participants the chat message mentions. See <a href="#chat-mentions">Chat mentions</a>.</p></td></tr><tr><td>removeChatMessage</td><td><code>(id: string, sig?: string | null)</code></td><td><p>Mark a chat message with <code>removed: true</code> in the rooms state's <code>chatMessages</code>.</p><p>To remove a chat message, a <code>sig</code> provided in a previously sent ChatMessage must be included.</p><p>Hosts can remove any chat message without needing to send any <code>sig.</code></p></td></tr><tr><td>toggleCamera</td><td><code>(enabled?: boolean) => void</code></td><td>Change the state of your camera</td></tr><tr><td>toggleMicrophone</td><td><code>(enabled?: boolean) => void</code></td><td>Change the state of your microphone</td></tr><tr><td>toggleHdMode</td><td><code>(enabled?: boolean) => void</code></td><td>Change the state of video quality between high-definition and standard-definition. Default <code>true</code></td></tr><tr><td>toggleLowDataMode</td><td><code>(enabled?: boolean) => void</code></td><td>Change the state of low data mode</td></tr><tr><td>toggleAudioOnlyMode</td><td><code>(enabled?: boolean, options?:</code> <a href="../types.md#toggleaudioonlymodeoptions"><code>ToggleAudioOnlyModeOptions</code></a><code>) => void</code></td><td>Enable or disable audio-only mode. While enabled, all incoming video is paused and only audio is received. Omitting <code>enabled</code> toggles the current state. See <a href="./#audio-only-mode">Audio-only mode</a></td></tr><tr><td>toggleWidescreenMode</td><td><code>(enabled?: boolean) => void</code></td><td>Change the state of video width/height between 16:9 (widescreen) and 4:3 (standard). Default <code>true</code></td></tr><tr><td>toggleRaiseHand</td><td><code>(enabled?: boolean) => void</code></td><td>Toggle raising and lowering your hand in the meeting. Anyone who can use the <code>askToSpeak</code> host action, such as a host, can acknowledge your request with it.</td></tr><tr><td>acceptWaitingParticipant</td><td><code>(participantId: string) => void</code></td><td>Accept waiting participant</td></tr><tr><td>rejectWaitingParticipant</td><td><code>(participantId: string, response?: string) => void</code></td><td>Reject waiting participant, optionally with a message.</td></tr><tr><td>startScreenshare</td><td><code>() => void</code></td><td>Start local screen share</td></tr><tr><td>stopScreenshare</td><td><code>() => void</code></td><td>Stop local screen share</td></tr><tr><td>leaveRoom</td><td><code>() => void</code></td><td>Leave the room</td></tr><tr><td>joinBreakoutGroup</td><td><code>(group: string) ⇒ void</code></td><td>Join a breakout group.</td></tr><tr><td>joinBreakoutMainRoom</td><td><code>() ⇒ void</code></td><td>Join the main room in a breakout session.</td></tr><tr><td>switchCameraEffect</td><td><code>(effectId: string) => void</code></td><td>Enable a camera effect. Use <code>getUsableCameraEffectPresets()</code> to get a valid <code>effectId</code>.</td></tr><tr><td>switchCameraEffectCustom</td><td><code>(imageUrl: string) => Promise&#x3C;void></code></td><td>Enable a camera effect that uses a custom image (from the given URL) as the background.</td></tr><tr><td>clearCameraEffect</td><td><code>() ⇒ void</code></td><td>Disable a camera effect.</td></tr><tr><td>enableAudioDenoiser</td><td><code>() ⇒ void</code></td><td>Enable noise suppression on the local microphone stream. Automatically re-applied if the microphone device is later switched. Use <code>isAudioDenoiserSupported()</code> to check browser support first.</td></tr><tr><td>disableAudioDenoiser</td><td><code>() ⇒ void</code></td><td>Disable noise suppression on the local microphone stream.</td></tr><tr><td>startLiveCaptions</td><td><code>() ⇒ void</code></td><td>Start live captions for local participant only (if configured)</td></tr><tr><td>stopLiveCaptions</td><td><code>() ⇒ void</code></td><td>Stop live captions for local participant only (if configured)</td></tr><tr><td>cancelKnock</td><td><code>() => void</code></td><td>Withdraw your knock and leave the waiting room. Works while knocking and while on hold (<code>knock_on_hold</code>)</td></tr><tr><td>holdWaitingParticipant</td><td><code>(participantId: string, response?: string) => void</code></td><td>Put a waiting participant on hold, optionally with a message explaining why (for example "We're running 5 minutes late").<br><br>The participant stays in the waiting room and in your <code>waitingParticipants</code> list, so you can still accept or reject them later. Their connection status changes to <code>knock_on_hold</code> and the message is delivered in <code>knockResponse</code>. See <a href="https://docs.whereby.com/whereby-for-web-browser/react-based-browser-sdk/waiting-room-messages">Waiting room messages</a>.</td></tr></tbody></table>

#### Join stage

`state.joinStage` is the step `joinRoom()` is waiting on, such as `"organization"` or `"signal_connect"`, or `null` when no join is in progress. Use it to show users what a slow join is waiting for, or to give up on a join that stalls. See [`JoinRoomStage`](../types.md#joinroomstage) for the stages.

The SDK has no join timeout of its own. To add one, start a timer when the stage changes, and call `leaveRoom()` when it runs out. `joinRoom()` then rejects with `"join_cancelled"`, and the stage you gave up on tells you which step stalled.

```javascript
function MyRoom() {
    const { actions, state } = useRoomConnection("whereby_room_url");
    const { joinStage } = state;
    const { leaveRoom } = actions;

    // Give up when the join stays on one stage for 15 seconds
    React.useEffect(() => {
        if (!joinStage) return;

        const timer = setTimeout(() => {
            console.error(`Gave up joining the room, stalled at ${joinStage}`);
            leaveRoom();
        }, 15000);
        return () => clearTimeout(timer);
    }, [joinStage, leaveRoom]);

    // ...
}
```

{% hint style="info" %}
`joinStage` is `null` before `joinRoom()` is called, once the room is joined, after the join fails or is left, and while knocking on a locked room, so a timer like the one above doesn't run while a participant waits for a host. If the connection drops during a join, `joinStage` keeps reporting the stage. Rejoining after a dropped connection doesn't count as a join, so `joinStage` stays `null` while the SDK reconnects.
{% endhint %}

#### Join errors

`joinRoom()` rejects with a string when the room can't be joined:

| Error                                           | When                                                                                                                       |
| ----------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| `"organization_fetch_failed"`                   | The organization the room belongs to couldn't be fetched                                                                   |
| `"join_cancelled"`                              | The room was left (`leaveRoom()`, unmounting, or being kicked), or `joinRoom()` was called again, before the join finished |
| An error from the server, such as `"room_full"` | The server refused the join                                                                                                |

The [`JoinRoomErrorNames`](../types.md#joinroomerrornames) type lists the errors the SDK rejects with itself.

{% hint style="info" %}
When `joinRoom()` is called again before an earlier join finishes, the earlier promise rejects with `"join_cancelled"` and the new join carries on. The `"join_cancelled"` rejection isn't reported as unhandled, so a component that leaves on unmount without awaiting the join doesn't need to catch it. If it does catch errors, ignore `"join_cancelled"` there, as in the [usage example](./#usage).
{% endhint %}

#### Why you were removed

When you're removed from the room, `connectionStatus` becomes `"kicked"` and `kickReason` says why:

* `"end-meeting"`: someone ended the meeting for everyone with `endMeeting()`.
* `"kick"`: someone removed you with `kickParticipant()`.

The server sends other reasons too, such as `"time-limit"` and `"concurrency-controls"`, so handle values you don't expect. See [`KickReason`](../types.md#kickreason). `kickReason` is `null` until you're removed, and when the server sent no reason. It stays set after you're disconnected, and is cleared when you join again.

```tsx
const { connectionStatus, kickReason } = roomConnection.state;

if (connectionStatus === "kicked") {
    if (kickReason === "end-meeting") return <p>The meeting has ended</p>;
    if (kickReason === "kick") return <p>You were removed from the meeting</p>;
    return <p>You were disconnected from the meeting</p>;
}
```

#### Room integration actions

`startRoomIntegration`, `stopRoomIntegration` and `updateRoomIntegrationProps` share YouTube videos and Miro boards with the room. See [Room Integrations](room-integrations.md).

#### Chat mentions

To mention participants in a chat message, pass them as the 4th argument of `sendChatMessage`. A mention is a [`ChatMessageMention`](../types.md#chatmessagemention), `{ clientId, displayName }`, where `clientId` is the participant's `id`. Also write each mention in `text` as `@displayName`. Whereby's room app finds and highlights mentions by that text, so mentions work both ways between your app and the room app.

```tsx
import { useRoomConnection, type ChatMessageMention } from "@whereby.com/browser-sdk/react";

function Chat({ roomConnection }: { roomConnection: ReturnType<typeof useRoomConnection> }) {
    const { chatMessages, remoteParticipants } = roomConnection.state;
    const { sendChatMessage } = roomConnection.actions;

    function send(text: string) {
        const mentions: ChatMessageMention[] = remoteParticipants
            .filter((p) => p.displayName && text.includes(`@${p.displayName}`))
            .map((p) => ({ clientId: p.id, displayName: p.displayName }));
        sendChatMessage(text, undefined, undefined, mentions);
    }

    return (
        <div>
            {chatMessages.map((m) => (
                <p key={m.id} style={{ fontWeight: m.mentionsLocalParticipant ? "bold" : undefined }}>
                    {m.text}
                </p>
            ))}
            {/* An input that calls send(text) */}
        </div>
    );
}
```

Only `clientId` and `displayName` are sent, so a mention object can carry other fields. A mention without a string `clientId` or `displayName` throws a `TypeError`, and the SDK doesn't send the chat message. Participants have an `id`, not a `clientId`, so build each mention as above rather than passing a participant.

Received chat messages keep their `mentions`. The server passes them on without checking them, so the SDK drops malformed entries and strips any fields other than `clientId` and `displayName`. `mentions` is left out when there are none. Each message in `chatMessages` also has `mentionsLocalParticipant`, which is `true` when one of its mentions has your `clientId`.

{% hint style="info" %}
A participant's `clientId` changes when they leave and rejoin. A mention made before that won't match them afterwards, so `mentionsLocalParticipant` is `false` for it.
{% endhint %}

#### Audio-only mode

Audio-only mode pauses all incoming video and keeps audio flowing. It matches the "Disable videos" option in the standard Whereby app. Your own camera stays on unless you pass `autoDisableLocalCamera: true`, and it is not turned back on when you disable audio-only mode.

```javascript
const { actions, state } = useRoomConnection("whereby_room_url");

// enable audio-only mode (pauses all incoming video) with...
actions.toggleAudioOnlyMode(true);
// or, optionally also turn off the local camera when enabling...
actions.toggleAudioOnlyMode(true, { autoDisableLocalCamera: true });

// later, disable audio-only mode with...
actions.toggleAudioOnlyMode(false);

// check the state of audio-only mode at any time...
console.log(state.isAudioOnlyModeEnabled); // true or false
```

{% hint style="info" %}
Audio-only mode only affects what you receive. Other participants are not told when you turn it on.
{% endhint %}

#### Remote participant call quality

`state.remoteParticipantQualityReport` gives each remote participant in the room a call quality level of `"ok"`, `"warning"` or `"critical"`. Use it to show a connection quality indicator next to each participant.

```javascript
function MyRoom() {
    const { actions, state } = useRoomConnection("whereby_room_url");

    // A RemoteParticipantQualityReport object, keyed by clientId, with one entry per remote
    // participant. The component re-renders when it changes.
    console.log(state.remoteParticipantQualityReport);

    // e.g. look up the quality for a single participant
    const remoteParticipantQuality = state.remoteParticipantQualityReport[state.remoteParticipants[0]?.id]?.quality;

    // ...
}
```

`quality` is the worse of the participant's video and audio quality. The local participant is not included.

{% hint style="info" %}
The report reflects the quality of the media you receive from each remote participant. It is empty (`{}`) until the first quality scores arrive after joining a room, and is reset to empty after leaving, so a participant may not have an entry yet.
{% endhint %}

#### Local participant call quality

`state.localParticipantQualityReport` gives the local participant (you) a call quality level of `"ok"`, `"warning"` or `"critical"`, and a separate CPU level for the local device. Use it to warn users when their own connection or device is struggling.

```javascript
function MyRoom() {
    const { actions, state } = useRoomConnection("whereby_room_url");

    // A LocalParticipantQualityReport object.
    // The component re-renders when it changes.
    console.log(state.localParticipantQualityReport);

    console.log(`Call quality status for local client: ${state.localParticipantQualityReport.quality}`);
    // `cpu` is left out when the browser can't measure CPU pressure (no Compute Pressure API)
    console.log(`CPU status for local client: ${state.localParticipantQualityReport.cpu ?? "unsupported"}`);

    // ...
}
```

`quality` is the worse of the local participant's video and audio quality. `cpu` reflects CPU pressure on the local device, and does not affect `quality`.

{% hint style="info" %}
The report is empty (`{}`) until the first quality score arrives after joining a room, and is reset to empty after leaving, so `quality` may be `undefined`. `cpu` is only included in browsers that support the [Compute Pressure API](https://developer.mozilla.org/en-US/docs/Web/API/Compute_Pressure_API) (currently Chromium-based browsers), so a missing `cpu` means it isn't measured, not that it's `"ok"`.
{% endhint %}

#### Host actions

These actions are for hosts, and for the other roles the server allows them for. Before sending one, the SDK checks the local participant's `roleName` against [Who can use host actions](./#who-can-use-host-actions). If the role isn't allowed, it logs a warning and sends nothing. A participant joins as `host` with a valid host `roomKey` in the [`RoomConnectionOptions`](../types.md#roomconnectionoptions) when the [useRoomConnection](./) hook is created. A participant logged in as the room's owner joins as `owner`, even with a host room key.

<table><thead><tr><th width="239.33333333333331">Property</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td>lockRoom</td><td><code>(locked: boolean) => void</code></td><td>Lock (<code>true</code>) or unlock (<code>false</code>) the current room</td></tr><tr><td>muteParticipants</td><td><code>(participantIds: string[]) => void</code></td><td>Mute the specified remote participants</td></tr><tr><td>askToSpeak</td><td><code>(participantId: string) => void</code></td><td><p>Ask the specified remote participant to unmute their microphone and speak in the meeting.</p><p>This is typically useful in response to a <code>toggleRaiseHand</code> request from a participant in the meeting.</p></td></tr><tr><td>askToTurnOnScreenshare</td><td><code>(participantId: string) => void</code></td><td>Ask the specified remote participant to start screen sharing.</td></tr><tr><td>kickParticipant</td><td><code>(participantId: string) => void</code></td><td>Remove the specified remote participant from the meeting</td></tr><tr><td>endMeeting</td><td><code>(stayBehind?: boolean) => void</code></td><td><p>End the meeting for <em>all</em> remote participants.</p><p>If <code>stayBehind</code> is not provided or is not <code>true</code>, then the local participant will also leave the room</p></td></tr><tr><td>spotlightParticipant</td><td><code>(clientViewId: string) => void</code></td><td><p>Put a spotlight on a participant's camera or screenshare.</p><p>Pass the client view id (<code>ClientView.id</code>): the participant's id for their camera, <code>pres-&#x3C;participantId></code> for a remote participant's screenshare, or <code>local-screenshare</code> for your own screenshare.</p><p>When used in combination with the video grid, the spotlighted participant will move to the presentation stage, and their video cell will be bigger.</p></td></tr><tr><td>removeSpotlight</td><td><code>(clientViewId: string) => void</code></td><td><p>Remove the spotlight from a participant's camera or screenshare. Takes the same client view id as <code>spotlightParticipant</code>.</p><p>Anyone can remove the spotlight from their own camera or screenshare. Removing it from someone else's needs a role that can spotlight.</p></td></tr><tr><td>stopParticipantScreenshare</td><td><code>(participantId: string) => void</code></td><td>Forcefully stop remote participants screen share (if they are currently sharing their screen in the meeting)</td></tr><tr><td>startCloudRecording</td><td><code>() ⇒ void</code></td><td>Start cloud recording (if configured)</td></tr><tr><td>stopCloudRecording</td><td><code>() ⇒ void</code></td><td>Stop cloud recording (if configured)</td></tr><tr><td>startLiveTranscription</td><td><code>() ⇒ void</code></td><td>Start live transcription (if configured)</td></tr><tr><td>stopLiveTranscription</td><td><code>() ⇒ void</code></td><td>Stop live transcription (if configured)</td></tr></tbody></table>

#### Who can use host actions

The SDK allows each action for the roles below, which are the roles the server allows it for. Until the room is joined, it uses the roles for a claimed room. A room is claimed when it belongs to an organization, as rooms created with the Whereby Embedded API do.

| Action                                                       | Methods                                                                                                                         | Claimed room | Unclaimed room                 |
| ------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------- | ------------ | ------------------------------ |
| Remove a participant, end the meeting                        | `kickParticipant`, `endMeeting`                                                                                                 | `owner`, `member`, `host`, `assistant` | Same                           |
| Ask to turn camera, microphone or screenshare on or off, ask to speak | `askToSpeak`, `askToTurnOnCamera`, `askToTurnOnScreenshare`, `muteParticipants`, `turnOffParticipantCameras`, `stopParticipantScreenshare` | `owner`, `member`, `host`, `assistant` | Same                           |
| Spotlight                                                    | `spotlightParticipant`, `removeSpotlight` (except on your own camera or screenshare), `broadcastToGroups`, `stopBroadcastToGroups` | `owner`, `member`, `host`, `assistant` | Same                           |
| Stop a room integration someone else started                 | `stopRoomIntegration` (see [Room Integrations](room-integrations.md)) | `owner`, `host`, `assistant` | Same                           |
| Lock the room, manage breakout groups                        | `lockRoom`, the [breakout host actions](./#breakout-host-actions) except `broadcastToGroups` and `stopBroadcastToGroups` | `owner`, `member`, `host`, `assistant` | `visitor`, `granted_visitor` |

The server can still refuse an action the SDK allows, for example when the room's plan or organization doesn't support it. The SDK doesn't check the role for the waiting room, cloud recording and live transcription actions, and leaves those to the server.

#### **Breakout host actions**

Hosts can start, configure and steer a breakout session with the actions below. They need a role that can manage breakout groups (see [Who can use host actions](./#who-can-use-host-actions)) _and_ a group (SFU) room. `broadcastToGroups` and `stopBroadcastToGroups` spotlight the participant, so they need a role that can spotlight instead. Check `state.breakout.isAvailable` before showing breakout controls in your UI, and read `state.breakout.error` if an action is refused. See Breakout sessions for the full flow.

| Property                        | Type                                                    | Description                                                                                                                                                                                                                                                                                                   |
| ------------------------------- | ------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| startBreakoutSession            | `(options: StartBreakoutSessionOptions) => void`        | Start a breakout session with the given groups, optional participant assignments and session settings                                                                                                                                                                                        |
| updateBreakoutSession           | `(options: UpdateBreakoutSessionOptions) => void`       | Update the groups, assignments and/or settings. Can be called both before and during a session, only the fields you pass are changed                                                                                                                                                         |
| stopBreakoutSession             | `() => void`                                            | End the breakout session and return participants to the main room                                                                                                                                                                                                                            |
| assignBreakoutParticipants      | `(assignments: { [clientId: string]: string }) => void` | <p>Assign participants to groups, as a map of <code>clientId → groupId</code>.<br><br>Merged with the current assignments: participants you leave out keep theirs, and an empty <code>groupId</code> unassigns a participant.</p>                                                |
| assignAllBreakoutParticipants   | `() => void`                                            | Randomly distribute all remote participants evenly across the groups                                                                                                                                                                                                                         |
| unassignAllBreakoutParticipants | `() => void`                                            | Clear every group assignment                                                                                                                                                                                                                                                                 |
| shuffleBreakoutParticipants     | `() => void`                                            | Re-distribute the already-assigned participants randomly across the groups. Participants without an assignment are left out                                                                                                                                                                  |
| extendBreakoutTimer             | `(seconds?: number) => void`                            | Give the groups more time by adding to the timer duration. Defaults to 60 seconds                                                                                                                                                                                                            |
| stopBreakoutTimer               | `() => void`                                            | Turn the timer off without ending the session — the groups keep running until you call `stopBreakoutSession`                                                                                                                                                                                 |
| broadcastToGroups               | `(participantId: string) => void`                       | <p>Broadcast a main-room participant into every breakout group, so they can make an announcement without visiting each group.<br><br>This spotlights the participant, and participants inside a group will see them in <code>state.breakout.broadcastingParticipants</code>.</p> |
| stopBroadcastToGroups           | `(participantId: string) => void`                       | Stop broadcasting the participant into the groups (removes their spotlight)                                                                                                                                                                                                                  |

### events

Event emitter which emits notification events as they are happening inside of the room.

It's possible to subscribe and unsubscribe to events using the `events.on` and `events.off` methods.

| Event                     | Payload                                                                                                      | Description                                                                                                                                                                                                                                                                          |
| ------------------------- | ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| \*                        | [NotificationEvent](../types.md#notificationevent)                                                           | Listen for all events                                                                                                                                                                                                                                                                |
| requestAudioEnable        | [NotificationEvent](../types.md#notificationevent)<[RequestAudioEvent](../types.md#requestaudioevent)>       | <p>A host is asking for the local participant to speak in the meeting.</p><p>The local participant should be notified when this event is received and prompted to trigger <code>actions.toggleMicrophone(true)</code> if or when they are ready to speak</p>                         |
| requestAudioDisable       | [NotificationEvent](../types.md#notificationevent)<[RequestAudioEvent](../types.md#requestaudioevent)>       | A host has forcibly muted your microphone                                                                                                                                                                                                                                            |
| requestScreenshareEnable  | [NotificationEvent](../types.md#notificationevent)<[RequestScreenshareEvent](../types.md#requestaudioevent)> | <p>A host is asking for the local participant to share their screen in the meeting.</p><p>The local participant should be notified when this event is received and prompted to trigger <code>actions.startScreenshare()</code> if or when they are ready to start screen sharing</p> |
| requestScreenshareDisable | [NotificationEvent](../types.md#notificationevent)<[RequestScreenshareEvent](../types.md#requestaudioevent)> | A host has forcibly stopped your screen share                                                                                                                                                                                                                                        |
| signalTrouble             | [NotificationEvent](../types.md#notificationevent)<[SignalStatusEvent](../types.md#signalstatusevent)>       | There is a problem with the internet connection and a connection to our signal server can not be established                                                                                                                                                                         |
| signalOk                  | [NotificationEvent](../types.md#notificationevent)<[SignalStatusEvent](../types.md#signalstatusevent)>       | Internet connectivity is present or it has been restored after `signalTrouble`                                                                                                                                                                                                       |
| chatMessageReceived       | [NotificationEvent](../types.md#notificationevent)<[ChatMessageEvent](../types.md#chatmessageevent)>         | A chat message was sent by a remote participant                                                                                                                                                                                                                                      |

#### **Breakout events**

Emitted to every participant in a room with an active breakout session.

| Event                 | Payload                                         | Description                                                                                                                                                                             |
| --------------------- | ----------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| breakoutGroupAssigned | `NotificationEvent<BreakoutGroupAssignedEvent>` | The local participant was assigned to a breakout group. Use this to prompt them to join, or to explain an imminent automatic move. Being _u&#x6E;_&#x61;ssigned does not emit an event. |
| breakoutTimerEnding   | `NotificationEvent<BreakoutTimerEvent>`         | The breakout timer is about to run out. A good moment to warn the groups that they'll be sent back to the main room shortly                                                             |
| breakoutTimerEnded    | `NotificationEvent<BreakoutTimerEvent>`         | The breakout timer ran out                                                                                                                                                              |
| breakoutTimerExtended | `NotificationEvent<BreakoutTimerEvent>`         | A host added time to the running breakout timer                                                                                                                                         |

#### Host events

Participants whose role can use `askToSpeak` (see [Who can use host actions](./#who-can-use-host-actions)) get these events:

| Event             | Payload                                                                                                    | Description                                                                                                                                                                                                                                                                                                                 |
| ----------------- | ---------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| remoteHandRaised  | [NotificationEvent](../types.md#notificationevent)<[StickyReactionEvent](../types.md#stickyreactionevent)> | <p>A remote participant has raised their hand to request to speak in the meeting.</p><p>The local host participant should be notified when this event is received and prompted to trigger <code>actions.askToSpeak(participantId)</code> if or when they want to invite the remote participant to speak in the meeting.</p> |
| remoteHandLowered | [NotificationEvent](../types.md#notificationevent)<[StickyReactionEvent](../types.md#stickyreactionevent)> | <p>A remote participant who previously had their hand raised has now lowered their hand.</p><p>Any previous raised hand notifications shown for this remote participant should be cancelled and no further action is needed from the local host participant.</p>                                                            |

## Usage

```tsx
import * as React from "react";
import { useRoomConnection, VideoView } from "@whereby.com/browser-sdk/react";

function MyCallUX( { roomUrl, localStream }) {
    const { state, actions, events } = useRoomConnection(
        "<room_url>"
        {
            localMediaOptions: {
                audio: true,
                video: true,
            }
        }
    );

    const { connectionState, remoteParticipants } = state;
    const { joinRoom, leaveRoom, toggleCamera, toggleMicrophone } = actions;
    
    React.useEffect(() => {
        joinRoom().catch(error => {
            // Leaving before the join finishes (on unmount, for example) cancels it
            if (error !== "join_cancelled") console.error("Could not join room", error);
        });
        return () => leaveRoom();
    }, []);

    // listen to all notification events on mount and unlisten on unmount
    React.useEffect(() => {
        if(!events) return;
        const handleEvents = (e) => console.log(e);
        events.on("*", handleEvents);
        return () => events && events.off("*", handleEvents);
    }, []);

    return <div className="videoGrid">
        { /* Render any UI, making use of state */ }
        { remoteParticipants.map((p) => (
            <VideoView key={p.id} stream={p.stream} />
        )) }
    </div>;
}
```

[^1]: Only needed when the roomConnectionStatus is `room_locked`
