
### `FCMStream\Core`

*As `FCMStream\Callbacks` extends from `FCMStream\Core`, you can use in both cases the following functions.*

#### `new FCMStream\Core($senderID, $apiKey, $debugFile, [$debugLevel], [$retryCounter], [$sleepSecondsBeforeReconnection], [$isDebugMode], [$timeoutConnection])`

Configure the connection between the Server and Firebase Cloud Messaging one.

- `$senderId` - int: The FCM Sender ID. See [Sender ID](https://firebase.google.com/docs/cloud-messaging/concept-options#senderid).
- `$apiKey` - string: The FCM Api Key. See [Api Key](https://firebase.google.com/docs/cloud-messaging/concept-options#apikey).
- `$debugFile` - string|null: Path to the file which will contains all logs. If `null`, all logs will be written in PHP ones.
- `$debugLevel` - *(optional)* int:  Determine how verbose the script must be. Can be `Logs::DEBUG` for all logs, `Logs::WARN` for important ones and `Logs::ANY` for any logs. Default: `Logs::WARN`.
- `$retryCounter` - *(optional)* int: How many times we try to reconnect to the FCM server before stopping the script execution. Default: `10`.
- `$sleepSecondsBeforeReconnection` - *(optional)* int: How many seconds we wait before reconnecting to the FCM server after an unknowned error. Default: `10`.
- `$isDebugMode` - *(optional)* int: Determine if the script is in production mode or not. Can be `Configuration::PROD` for production and `Configuration::DEBUG` for debugging. Default: `Configuration::PROD`
- `$timeoutConnection` - *(optional)* int: Timeout in seconds of the connection between the server and the FCM one. Default: `30`.

#### `stream()` 

Launch the connection between the server and the FCM one and start listening.

- `@throws FCMConnectionException`

#### `enableOnLoopMethod($microseconds)` 

Define how often the `onLoop()` method is called (each $microseconds). If this method is not called, the `onLoop()` method will never be called. **⚠️ Warning! The smaller $microseconds value, the more CPU usage will increase.**

- `$microseconds` - int: all combians of microseconds the `onLoop()` method will be called. Default: `150000000` (= 150 seconds)

#### `onSend($from, $messageId, $actions)`

Triggered when a message has been acknowledge by the FCM server.

- `$from` - string: FCM ID of the acknowledge message recipient.
- `$messageId` - string: Message ID of the acknowledge message.
- `$actions` - Actions: Instance of the Actions class allowing sending messages.

#### `onReceipt($from, $messageId, $status, $timestamp, $actions)`

Triggered when a delivery receipt of a message requesting one has been received. This method is reserved for messages sent with the attribute `delivery_receipt_requested` set to `true`. Take care, this method is not supported for messages sent to iOS devices. See [delivery_receipt](https://firebase.google.com/docs/cloud-messaging/xmpp-server-ref#delivery_receipt). 

- `$from` - string: FCM ID of the acknowledge message recipient.
- `$messageId` - string: Message ID of the acknowledge message.
- `$status` - string: This parameter specifies the status of the receipt message. It is set to `MESSAGE_SENT_TO_DEVICE` to indicate the device has confirmed its receipt of the original message.
- `$timestamp` - int: The message sent timestamp.
- `$actions` - Actions: Instance of the Actions class allowing sending messages.

#### `onReceiveMessage($data, $timeToLive, $from, $messageId, $packageName, $actions)`

Triggered when a message has been received by the server.

- `$data` - string: Content payload of the message received.
- `$timeToLive` - int: how long in seconds the message will be kept on the FCM server.
- `$from` - string: FCM ID of the sender.
- `$messageId` - string: Message ID of the message received.
- `$packageName` - string: Package name of the application that sent the message.
- `$actions` - Actions: Instance of the Actions class allowing sending messages.

#### `onFail([$error], [$errorDescription], [$from], [$messageId], Actions $actions)`

Triggered when an error occurred such as bad FCM ID, invalid JSON payload... 

- `$error` - null|string: XMPP error code or Stanza error text. See [XMPP error code](https://firebase.google.com/docs/cloud-messaging/xmpp-server-ref#error-codes) and [Stanza error](https://firebase.google.com/docs/cloud-messaging/server#stanza).
- `$errorDescription` - null|string: Description of the error.
- `$from` - null|string: FCM ID of the user to whom the error action is directed such as a message (if the error is linked to an directed action).
- `$messageId` - null|string: Message ID of the message that caused the error (if it's the case).
- `$actions` - Actions: Instance of the Actions class allowing sending messages.

*NOTE:* Sometimes the error can be fatal and close the XMPP connection. Then, the script tries to reconnect itself to the FCM server. It can justify that a message is sent many seconds after the triggering of `onFail()` method. 

#### `onExpire($from, $newFCMId, $actions)`

Triggered when a FCM ID has expired.

- `$from` - string: FCM ID to which a message was sent and which has expired.
- `$newFCMId` - string: new FCM ID in replacement of the `$from` one.
- `$actions` - Actions: Instance of the Actions class allowing sending messages.

#### `onLoop($actions)`

This method is called only if the `enableOnLoopMethod()` method has been called. See [here](#enableonloopmethodmicroseconds) how to define all the micro-seconds it should be called. The method has ben created to allow sending messages and not only responding to received ones.

- `$actions` - Actions: Instance of the Actions class allowing sending messages.

***

### `FCMStream\Actions`

#### `sendMessage($message)`

Send the message passed as parameter.

- `$message` - Message: Message object that must be sent to the FCM server.
- `@throws FCMConnectionException`
- `@throws FCMMessageFormatException`

***

### `FCMStream\Message`

Class designed to format a message as JSON.

#### `new FCMStream\Message([$to], [$condition], [$messageId], [$collapseKey], [$priority], [$contentAvailable], [$mutableContent], [$timeToLive], [$deliveryReceiptRequested], [$dryRun], [$data], [$notification])`

- `$to` - *(optional)* null|string: This parameter specifies the recipient of a message.
The value can be a device's registration token, a device group's notification key, or a single topic (prefixed with  `/topics/`). To send to multiple topics, use the  `condition`  parameter.
- `$condition` - *(optional)* null|string: This parameter specifies a logical expression of conditions that determines the message target. See [Downstream XMPP Message](https://firebase.google.com/docs/cloud-messaging/xmpp-server-ref#downstream-xmpp-messages-json)
- `$messageId` - *(optional)* null|string: This parameter uniquely identifies a message in an XMPP connection. This parameter is required and mustn't be `null`. 
- `$collapseKey` - *(optional)* null|string: This parameter identifies a group of messages (e.g., with `collapse_key: "Updates Available"`) that can be collapsed so that only the last message gets sent when delivery is resumed. See [Downstream XMPP Message](https://firebase.google.com/docs/cloud-messaging/xmpp-server-ref#downstream-xmpp-messages-json)
- `$priority`- *(optional)* int: Set the priority of the message. Can be `Message::PRIORITY_NORMAL` or `Message::PRIORITY_HIGH`. Default: `Message::PRIORITY_NORMAL`
- `$contentAvailable` - *(optional)* null|boolean: On iOS, use this field to represent `content-available` in the APNs payload. See [Downstream XMPP Message](https://firebase.google.com/docs/cloud-messaging/xmpp-server-ref#downstream-xmpp-messages-json). Default: `null`.
- `$mutableContent` - *(optional)* null|boolean: Currently for iOS 10+ devices only. On iOS, use this field to represent `mutable-content` in the APNS payload. See [Downstream XMPP Message](https://firebase.google.com/docs/cloud-messaging/xmpp-server-ref#downstream-xmpp-messages-json). Default: `null`.
- `$timeToLive` - *(optional)* int: how long in seconds the message will be kept on the FCM server. Must be between `0` and `2419200` (4 weeks). Default: `2419200`.
- `$deliveryReceiptRequested` - *(optional)* boolean: This parameter lets the app server request confirmation of message delivery. [Delivery receipt](https://firebase.google.com/docs/cloud-messaging/xmpp-server-ref#ccs) is not supported yet. Default: `false`.
- `$dryRun` - *(optional)* boolean: This parameter, when set to `true`, allows developers to test a request without actually sending a message. Default: `false`.
- `$data` - *(optional)* null|array: This parameter specifies the key-value pairs of the message's payload. Default: `null`.
- `$notification` -  *(optional)* null|array: This parameter specifies the predefined, user-visible key-value pairs of the notification payload. This parameter is not fully supported yet. Default: `null`. 

For each parameter, `getters` and `setters` are provided.