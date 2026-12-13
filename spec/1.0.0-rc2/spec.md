# Sendspin Protocol Specification 1.0.0-rc2

Sendspin is a multi-room music experience protocol. The goal of the protocol is to orchestrate all devices that make up the music listening experience. This includes outputting audio on multiple speakers simultaneously, screens and lights visualizing the audio or album art, and wall tablets providing media controls.

This document is the normative specification. The non-normative [implementation guide](https://www.sendspin-audio.com/build/guide/) explains how to build a client or server on top of it, including the user experience around pairing.

## Licensing and trademarks

Sendspin 是 Open Home Foundation 的商标。实现该协议并不授予在商业产品上使用 Sendspin 名称或标志的权利；参见 [TRADEMARKS.md](https://github.com/Sendspin/spec/blob/main/TRADEMARKS.md)。

本材料按“现状”提供。贡献者和被许可人明确声明不提供与本材料相关的任何保证（明示的、默示的或其他形式的保证），包括对适销性、不侵权、特定用途适用性或权利所有权的默示保证。实现或以其他方式使用本材料的全部风险由实现者和用户自行承担。在任何情况下，贡献者或被许可人均不对任何其他方承担因本交付物或其管辖协议所引起的任何诉由而导致的利润损失或任何形式的间接、特殊、附带或后果性损害的责任，无论该责任基于违约、侵权（包括过失）还是其他原因，也无论对方成员是否已被告知发生此类损害的可能性。
## 规范性语言

本文档中的关键词 "MUST"、"MUST NOT"、"REQUIRED"、"SHALL"、"SHALL NOT"、"SHOULD"、"SHOULD NOT"、"RECOMMENDED"、"NOT RECOMMENDED"、"MAY" 和 "OPTIONAL"，当且仅当它们像此处所示以全大写形式出现时，应按照 BCP 14 [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119) [RFC 8174](https://www.rfc-editor.org/rfc/rfc8174) 中所描述的方式进行解释。
## 协议概述

## <a id="normative-language"></a><a id="section-1"></a>1. Normative language

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "NOT RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in BCP 14 [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119) [RFC 8174](https://www.rfc-editor.org/rfc/rfc8174) when, and only when, they appear in all capitals, as shown here.

## <a id="protocol-overview"></a><a id="section-2"></a>2. Protocol overview

A typical session, from handshake through playback to disconnect:

```mermaid
sequenceDiagram
    participant Client
    participant Server

    Note over Client,Server: Noise handshake complete (see Communication)

    Server->>Client: server/hello (name)
    Client->>Server: client/hello (roles and capabilities)
    Server->>Client: server/activate (activities, active_roles)

    loop Continuous clock sync
        Client->>Server: client/time (client clock)
        Server->>Client: server/time (timing + offset info)
    end

    Note over Client,Server: Clock synchronization established
    Client->>Server: client/state (available: true, player: volume, muted)

    alt Stream starts
        Server->>Client: stream/start (codec, format details)
    end

    Server->>Client: group/update (playback_state, group_id, group_name)
    Server->>Client: server/state (metadata, controller, color)

    loop During playback
        alt Player role
            Server->>Client: binary Type 4 (audio chunks with timestamps)
        end
        alt Artwork role
            Server->>Client: binary Types 8-11 (artwork channels 0-3)
        end
        alt Visualizer role
            Server->>Client: binary Types 16-20 (loudness, beat, f_peak, spectrum, peak)
        end
    end

    alt Player changes preferred format
        Client->>Server: client/state (player: format)
        Server->>Client: stream/start (player: new format)
    end

    alt Seek operation
        Server->>Client: stream/clear (roles: [player, visualizer])
    end

    alt Track jump (skip to different track)
        Server->>Client: stream/clear (roles: [player, visualizer])
    end

    alt Controller role
        Client->>Server: client/command (controller: play/pause/seek/volume/switch/etc)
    end

    alt State changes
        Client->>Server: client/state (state and/or player changes)
    end

    alt Server commands player
        Server->>Client: server/command (player: volume, mute)
    end

    Server->>Client: stream/end (ends all role streams)

    alt Graceful disconnect
        Client->>Server: client/goodbye (reason)
        Note over Client,Server: Server initiates disconnect
    end
```
## 定义

## <a id="definitions"></a><a id="section-3"></a>3. Definitions

- **Server** - orchestrates all devices, generates audio streams, manages players and clients, provides metadata
- **Client** - a device or application that can play audio, capture audio inputs, visualize audio, display metadata, display colors, or provide music controls. Has different possible roles (player, source, metadata, controller, artwork, visualizer, color). Every client has a unique identifier
  - **Player** - receives audio and plays it in sync. Has its own volume and mute state and preferred format settings
  - **Source** - captures audio from a local input and streams it to the server
  - **Controller** - controls the group this client is part of
  - **Metadata** - displays text metadata (title, artist, album, etc.)
  - **Artwork** - displays artwork images. Has preferred format for images
  - **Visualizer** - visualizes music. Has preferred format for audio features
  - **Color** - receives colors derived from the current audio
- **Group** - a group of clients. Each client belongs to exactly one group, and every group has at least one client. Every group has a unique identifier. Each group has the following states: list of member clients, volume, mute, and playback state
- **Multichannel group** - players that together play one multichannel layout, such as a stereo pair or a 5.1 system, each playing one or more of its channels. Unlike a group, a multichannel group is stored on each of its members and stays when a server restarts, so every server can find it. A server plays to a multichannel group by putting its available members in one group
- **Stream** - client-specific details on how binary data is formatted and sent in either direction. Each role's stream is managed separately. For server-to-client streams, each client receives its own independently encoded stream based on its capabilities and preferences. For players, the server sends audio chunks as far ahead as the client's buffer capacity allows. For artwork clients, the server sends album artwork and other visual images through the stream
- **CSPRNG** - a cryptographically secure pseudorandom number generator seeded with sufficient entropy ([RFC 4086](https://www.rfc-editor.org/rfc/rfc4086)); a hardware RNG qualifies
- **Identity** - a Curve25519 keypair used to identify a client or server in the [Noise](#encryption) handshake. The base64url-encoded public key (43 characters, no padding) serves as the `client_id` or `server_id`. Persistent across reboots. The private key MUST be drawn from a CSPRNG.
- **Long-term PSK** - a 32-byte pre-shared symmetric secret established during [pairing](#pairing) and mixed into the [Noise](#encryption) handshake state for every subsequent connection. MUST be drawn from a CSPRNG.
- **Pairing PSK** - a 32-byte symmetric secret used as the PSK in the [pairing PSK method](#pairing). It is always distributed alongside the client's static public key (`client_id`), which the server needs to verify the client identity. The operator enters it into the server as a [pairing token](#pairing-token), copied as text or scanned as a QR code. Distinct from the long-term PSK that pairing produces. MUST be drawn from a CSPRNG.
- **Pairing code** - a value used in code-based [pairing](#pairing) methods. The static-pairing-code method uses a fixed 8-digit decimal value; the dynamic-pairing-code method uses a per-session generated value, emitted as a 6-digit decimal code or as a QR code (see [Dynamic pairing code flow](#dynamic-pairing-code-flow)).
- **Factory reset** - returns a device to its manufactured state: credentials and settings the manufacturer provisioned (identity keypair, pairing PSK, static pairing code, a calibrated [output delay](#client--server-clientstate-player-object)) are restored; everything accumulated since, pairing records included, is cleared.
- **Paired session** - a session keyed by a long-term PSK, meaning the client holds a pairing record for the server. Sessions keyed by the pairing PSK or the Sentinel PSK are **unpaired**, which limits the server to a pairing exchange, or to normal playback and control flows where [unpaired access](#unpaired-access) is enabled. Neither side sends this on the wire: both derive it from the PSK that matched during the [Noise](#encryption) handshake.
- **Plain text** - a string meant to be read by a person. A receiver MUST NOT interpret it as links or markup, and MUST escape it when embedding it in a format that would.

## <a id="role-versioning"></a><a id="section-4"></a>4. Role versioning

Roles define what capabilities and responsibilities a client has. All roles use explicit versioning with the `@` character: `<role>@<version>` (e.g., `player@v1`, `controller@v1`). This role-version identifier MUST be at most 64 bytes of ASCII in 0x21-0x7e other than `"` and `\`.

### 优先级与激活

客户端在 `supported_roles` 中按优先级顺序列出角色（最优先的排在最前）。如果客户端支持某个角色的多个版本，则应当（SHOULD）全部列出：`["player@v2", "player@v1"]`。

### <a id="priority-and-activation"></a><a id="section-4.1"></a>4.1. Priority and activation

消息对象键（例如 `player?`、`controller?`）使用不带版本号的角色名称。服务器根据客户端的 `active_roles` 确定应使用的版本。

### 检测过期的服务器

服务器应当跟踪客户端请求其未实现的角色或角色版本的情况（以 `_` 开头的角色除外）。这表明客户端所支持的角色版本比服务器更新，服务器需要更新。

### <a id="detecting-outdated-servers"></a><a id="section-4.2"></a>4.2. Detecting outdated servers

### 应用特定的角色

规范之外的自定义角色以 `_` 开头，并且在通告（advertise）时必须包含明确的版本号（例如 `_myapp_controller@v1`、`_custom_display@v1`）。为避免独立厂商之间发生冲突，自定义角色名称应当包含厂商专属前缀（例如 `_vendorname_role`）。

### <a id="application-specific-roles"></a><a id="section-4.3"></a>4.3. Application-specific roles

本节描述本规范的未来修订版本如何添加标准协议功能、角色（role）和角色版本。它不会授予[应用特定角色](#application-specific-roles)额外的权限。

Their binary message types come from the unmanaged 192-255 range: an application-specific role's own definition assigns its types. Versions of one role family MAY share types, but a client MUST NOT advertise roles of different families that use the same type.

## <a id="protocol-evolution"></a><a id="section-5"></a>5. Protocol evolution

改变整个连接范围行为的功能（例如准入或所有权）必须定义双方对等端如何选择加入，以及未选择加入时会发生什么。它不得破坏适用于其他连接上未选择加入的对等端的协议规则。对某个角色的支持不得被视为对单独的整个连接范围功能的支持，除非该角色版本明确包含这种支持。
## 建立连接

Sendspin 有两种标准的连接建立方式：服务器发起和客户端发起。建议（RECOMMENDED）使用服务器发起的连接，因为它们能提供标准化的多服务器行为。

服务器必须（MUST）支持下述两种方法。客户端同一时间必须恰好使用这两种方法中的一种，并相应地进行广播或发现。

WebSocket 传输必须是纯 `ws://`。机密性与完整性由 WebSocket 载荷内部的 [Noise 层](#encryption) 端到端地提供。

## <a id="establishing-a-connection"></a><a id="section-6"></a>6. Establishing a connection

Sendspin has two standard ways to establish connections: server-initiated and client-initiated. Server-initiated connections are RECOMMENDED as they provide standardized multi-server behavior.

服务器通过 mDNS 发现可用的客户端，并使用所广播的地址和路径通过 WebSocket 连接到每个客户端。

Connections to an address advertised via mDNS MUST use plain `ws://`. Confidentiality and integrity are provided end to end by the [Noise layer](#encryption) inside the WebSocket payloads.

### <a id="server-initiated-connections"></a><a id="section-6.1"></a>6.1. Server-initiated connections

#### 多个服务器（服务器发起）

The server discovers available clients through mDNS and connects to each client via WebSocket using the advertised address and path. The server SHOULD only connect to an advertised address that is not a loopback or unspecified address, and only when the advertised `path` matches the `path-absolute` rule of [RFC 3986](https://www.rfc-editor.org/rfc/rfc3986#section-3.3). The server MUST NOT include an `Origin` header in the upgrade request.

The client MUST reject a WebSocket upgrade request to its Sendspin endpoint that carries an `Origin` header.

The TXT `name` SHOULD match the `name` the client sends in [`client/hello`](#client--server-clienthello). It is only a discovery-time hint; if the two differ, the `client/hello` value is authoritative. The TXT `name` is [plain text](#definitions).

Clients MUST NOT manually connect to servers while advertising `_sendspin._tcp`.

#### <a id="multiple-servers-server-initiated"></a><a id="section-6.1.1"></a>6.1.1. Multiple servers (server-initiated)

A client admits one connection at a time. It MAY admit more, as long as at most one admitted connection has `'playback'` in its [`activities`](#server--client-serveractivate) and at most one has `'pairing'`. One connection MAY have both.

Clients MUST persistently store the `server_id` of the server that most recently held an admitted connection while `'playback'` was among its `activities` (the **last-playback server**).

When a new server connects, the client lets the handshake complete before applying admission; the new connection is provisional until its first [`server/activate`](#server--client-serveractivate) declares its activities. The client arbitrates that activation and every later one, and MUST NOT arbitrate an activation that is not [admissible](#server--client-serveractivate).

An activation conflicts with another admitted connection when it declares an activity, `'playback'` or `'pairing'`, that the other connection already has in its `activities`. On a client that admits only one connection at a time, an activation on a provisional connection always conflicts with the admitted connection. A client MAY cap how many connections it admits at once. When a client is at its cap and an activation on a provisional connection conflicts with no admitted connection, it conflicts with each admitted connection with empty `activities` instead, and the client rejects it if there is none. The client compares the activating connection with each connection it conflicts with, classifying each by the highest-ranked activity in its `activities`, and the activating connection by those the activation declares, from highest to lowest:

- `'playback'`
- `'pairing'`

A connection with empty `activities` ranks lowest. The activating connection wins when it ranks higher or equal, and loses when it ranks lower. Two exceptions:

- A connection with a [pairing attempt](#entering-and-leaving-pairing) in progress is not displaced: the activating connection loses against it.
- When both connections have empty `activities`, the activating connection wins only if its `server_id` matches the last-playback server (and the other's does not).

The client applies an activation that conflicts with no connection or wins against every connection it conflicts with, admitting its connection if provisional, and displaces those connections. Otherwise it rejects the activating connection.

A provisional connection that has not sent `server/activate` within 30 seconds is dropped. Clients MAY cap how many provisional connections they hold at once, rejecting further incoming connections as if they were lower priority.

A displaced connection receives [`client/goodbye`](#client--server-clientgoodbye) reason `'another_server'` (or [`pair/abort`](#client--server-pairabort) reason `'concurrent_attempt'` if it is a pairing handshake). A rejected connection, provisional or admitted, receives [`client/goodbye`](#client--server-clientgoodbye) reason `'concurrent_attempt'` (or [`pair/abort`](#client--server-pairabort) reason `'concurrent_attempt'` if the rejected activation declares `'pairing'`). The client then closes the connection.

A server that already holds a connection to a client MUST NOT open another connection to it for pairing. It pairs on the existing connection instead.

### <a id="client-initiated-connections"></a><a id="section-6.2"></a>6.2. Client-initiated connections

如果客户端更倾向于由自己主动发起连接，而不是等待服务器来连接，则服务器必须可通过 mDNS 被发现，具体如下：
- 服务类型：`_sendspin-server._tcp.local.`
- 端口：Sendspin 服务器正在监听的端口（推荐：`8927`）
- TXT 记录：`path` 键指定 WebSocket 端点，必需（推荐值：`/sendspin`）
- TXT 记录：`name` 键指定服务器的友好名称（可选）

Clients SHOULD discover the server through mDNS. A client that discovers the server initiates a WebSocket connection using the advertised address and path. The client SHOULD only connect to an advertised address that is not a loopback or unspecified address, and only when the advertised `path` matches the `path-absolute` rule of [RFC 3986](https://www.rfc-editor.org/rfc/rfc3986#section-3.3).

The TXT `name` SHOULD match the `name` the server sends in [`server/hello`](#server--client-serverhello). It is only a discovery-time hint; if the two differ, the `server/hello` value is authoritative. The TXT `name` is [plain text](#definitions).

客户端在使用客户端发起的连接时不得广播 `_sendspin._tcp`。

#### <a id="multiple-servers-client-initiated"></a><a id="section-6.2.1"></a>6.2.1. Multiple servers (client-initiated)

与服务器发起的连接不同，服务器无法通过重新连接来重新夺回客户端。客户端如何处理多个已发现的服务器、如何进行服务器选择和切换，均由实现自行定义（implementation-defined）。

**注意：** 从这里开始，Sendspin 的运行不再依赖于连接是如何建立的。
## 加密

## <a id="encryption"></a><a id="section-7"></a>7. Encryption

### 模式

### <a id="pattern"></a><a id="section-7.1"></a>7.1. Pattern

Sendspin uses the `KKpsk2` Noise pattern. Both static keys are pre-known to both parties (the `client_id` of the client and the `server_id` of the server are the static public keys), and a [pre-shared key](#pre-shared-key) is mixed in at the end of the handshake's second message.

**安全特性。** 前向保密（forward secrecy）由每次握手中的临时密钥 DH 提供：静态密钥或 PSK 的泄露不会追溯解密先前会话的传输流量（例外是第一条握手消息的负载，可用客户端的静态密钥恢复）。重放保护由 Noise 的按方向传输计数器提供；重复或乱序的密文将导致 AEAD 解密失败并中止连接。

**Security properties:** Forward secrecy is provided by the ephemeral-key DH in each handshake: compromise of static keys or the PSK does not retroactively decrypt prior sessions' transport traffic (the exception is the first handshake message's payload, recoverable with the client's static key). Replay protection is provided by Noise's per-direction transport counter; a repeated or out-of-order ciphertext fails AEAD decryption and aborts the connection.

### <a id="cipher-suites"></a><a id="section-7.2"></a>7.2. Cipher suites

- `25519_ChaChaPoly_SHA256` - 适合软件实现的套件
- `25519_AESGCM_SHA256` - 硬件加速套件（AES-NI / ARMv8 Crypto Extensions）

- `'25519_ChaChaPoly_SHA256'` - software-friendly suite
- `'25519_AESGCM_SHA256'` - hardware-accelerated suite (AES-NI / ARMv8 Crypto Extensions)

客户端选择一个套件并在 [`client/init`](#client--server-clientinit) 中声明；由于要求服务器支持每一种套件，因此无需协商。

### 身份

### <a id="identities"></a><a id="section-7.3"></a>7.3. Identities

**密钥轮换。** 每一方的静态密钥对都是长期使用的；标识符即公钥，因此轮换密钥对会改变身份。轮换了静态密钥对的服务器（例如，硬件重新配置、主机迁移、私钥丢失）在客户端看来是另一台服务器。希望在服务器迁移期间保持身份的操作者必须保留服务器的静态私钥（例如，作为服务器备份/恢复集的一部分）。

**Key rotation:** Each side's static keypair is intended to be long-lived; the identifier is the public key, so rotating the keypair changes the identity. A server that rotates its static keypair (e.g., reprovisioned hardware, migrated host, lost private key) appears to clients as a different server. Operators who want to preserve identity across server moves must preserve the server's static private key (e.g., as part of the server's backup/restore set).

### <a id="pre-shared-key"></a><a id="section-7.4"></a>7.4. Pre-shared key

为了让客户端在必须混入 PSK 之前选出正确的 PSK，服务器会在第一条握手消息的负载中包含 `psk_id` 和 `psk_category`。该标识符是一个 43 字符的 base64url 编码值（无填充），来自 32 字节的 SHA-256 输出，并由 PSK 确定性地派生：

```
psk_id = base64url(SHA-256("sendspin-psk-id-v1" || PSK))
```

标签为所示字面字符组成的 UTF-8 字节序列（无 NUL 终止符，无外层引号）；`||` 表示字节串联。同一公式适用于所有三种 PSK 类别（长期、配对、Sentinel）；客户端存储其每个 PSK 时都会标记其所属类别。`psk_category` 声明服务器将所引用的 PSK 用作哪个类别——`'lt'`（长期）、`'pr'`（配对）或 `'sn'`（Sentinel）——因此匹配会使双方绑定到同一类别，而该类别决定了后续的处理方式。三种情况均使用同一个握手模式（`KKpsk2`）；仅 PSK 输入不同。

The **Sentinel PSK** is a published constant used as the PSK input whenever no other PSK applies. It provides no authentication on its own (its value is public); authentication, when needed, is established later during [Pairing](#pairing). The Sentinel value is:

```
Sentinel PSK = SHA-256("sendspin-sentinel-psk-v1")
             = 0x1b5e24dbc1aed95fc2a5a338a90c05df44bd10f5ec1f4cd66cbf86272767b9d3
```

因此，其 `psk_id` 同样是一个公开的常量：

```
Sentinel psk_id = 0x185b15f6d2da4909bd1dc156a4ab206103abef0153bcd52d926170b95cf7ce8a
                = base64url "GFsV9tLaSQm9HcFWpKsgYQOr7wFTvNUtkmFwuVz3zoo"
```

The client decrypts the first handshake message's payload (possible without a PSK, as noted above), compares the included `psk_id` to the hash of each candidate PSK of the declared `psk_category`, and selects the one that matches. It then mixes that PSK in to process the second handshake message. If no candidate matches, the client falls back to the Sentinel PSK (see [Sentinel fallback](#sentinel-fallback)).

每个[长期 PSK](#definitions) 都会与服务器端的 `server_id` 一起持久化保存在[配对记录](#pairing-records)中。在 `psk_id` 匹配之后，客户端会验证匹配 PSK 所存储的 `server_id` 是否与 [`server/init`](#server--client-serverinit) 中的一致；不一致则握手失败。

### <a id="sentinel-fallback"></a><a id="section-7.5"></a>7.5. Sentinel fallback

A `psk_id` lookup miss means the server referenced a credential the client cannot use: the client lost its pairing record (e.g., a [factory reset](#definitions), [eviction](#pairing-records), or storage failure), an interrupted [pairing finalize](#server--client-serverpair-finalize) left the client without the record the server persisted, or the client holds the referenced PSK under a different category than the declared `psk_category`. On a lookup miss in the initial handshake the client completes the second handshake message with the Sentinel PSK instead of failing. The fallback applies only there: a miss during a [re-handshake](#re-handshake), and a failed stored-public-key post-match check (a misbinding, not a miss), fail the handshake as before.

服务器会使用其第一条消息所引用的 PSK 来验证第二条握手消息。如果验证失败且所引用的 PSK 不是 Sentinel，则服务器会在将握手视为失败之前，使用 Sentinel PSK 再次验证该消息。在 Sentinel 下通过验证的第二条消息是一个经过身份验证的**凭据不匹配信号**：握手会对客户端的静态密钥进行身份验证，因此该信号证明其持有者无法使用所引用的 PSK。仅有该信号本身，不得导致任何一方移除或替换记录。

会话会作为一个普通的[未配对](#definitions)、以 Sentinel 为密钥的会话继续进行，但在其配对记录存在期间，服务器不得激活角色或声明 `'playback'` 活动——会话要么承载[配对](#pairing)交换，要么保持空闲。服务器应当向其操作者呈现这一不匹配情况并提供重新配对；重新配对会替换记录并恢复正常服务。

### <a id="prologue"></a><a id="section-7.6"></a>7.6. Prologue

双方混入 Noise 握手状态的序言，是 [`client/init`](#client--server-clientinit) 的确切字节后接 [`server/init`](#server--client-serverinit) 的确切字节的串联，与线路上传输的内容完全一致（即 JSON 编码的 UTF-8 消息体，不含 WebSocket 帧封装）。这会将明文的 init 交换与握手绑定在一起；任何篡改都会导致握手失败。

双方必须对完全按发送和接收原样的原始消息字节进行哈希，而不是对解析后消息的重新编码。

### <a id="failure-handling"></a><a id="section-7.7"></a>7.7. Failure handling

仅凭明文 [`client/init`](#client--server-clientinit) 即可判定的服务器端失败——不受支持的 `version`、未知的 `suite`，或并非所定义结构的有效 JSON 的消息——属于 **init 失败**：服务器必须发送带有对应原因的 [`server/error`](#server--client-servererror)，然后关闭连接。该消息未经身份验证，因此该原因仅作为日志记录和操作者界面展示的提示。

A `client/init` that parses as JSON of the message envelope and whose `version` is an integer other than `1` is `'unsupported_version'` regardless of its other payload fields, since a future version may define a different shape. Every other shape failure, including input that is not valid JSON, is `'malformed'`; `suite` is checked after `version`, then the remaining fields.

Every other handshake-phase failure - a client-side rejection of `server/init`, a handshake timeout, a malformed inner `noise/handshake` payload, a `psk_id` lookup miss without the [Sentinel fallback](#sentinel-fallback), Noise AEAD failure, AEAD failure once in transport mode, or a cleartext message received after switching to transport mode - is a **silent failure**: the detecting side closes the connection without sending any further message.

实现应当设置超时（例如，30 秒），限定在序言和 Noise 握手阶段中每一方接收下一条预期消息的时间。

### <a id="re-handshake"></a><a id="section-7.8"></a>7.8. Re-handshake

服务器可以在传输模式下重新运行 Noise 握手，以便在不关闭 WebSocket 的情况下更换会话密钥——通常用于在成功[配对](#pairing)后将 会话提升为已配对状态、从 Sentinel 切换到配对 PSK，或在长时间运行的连接上轮换会话密钥。

由服务器发起，与初始握手相同。两条 [`noise/handshake`](#client--server-noisehandshake) 消息作为加密的二进制消息在当前通道内发送；noise 消息 1 中的 `psk_id` 和 `psk_category` 为新会话选择 PSK。`client/init` 和 `server/init` 不会重新发送——`client_id`、`server_id` 和 `suite` 延续使用。新握手的序言是先前握手的哈希 `h`。一旦新密钥就位，服务器必须发送 [`server/activate`](#server--client-serveractivate) 作为其在新密钥下的第一条消息。[`server/hello`](#server--client-serverhello) 和 [`client/hello`](#client--server-clienthello) 均不会重新发送。该激活是同一连接上的后续激活。激活规则（包括针对省略 `active_roles` 的规则）在新匹配的 PSK 下适用。

服务器在发送 Noise 消息 1 之后不得开始新的应用消息，客户端在收到该消息之后亦然，握手消息和 `server/activate` 除外。当服务器发送或客户端收到新的 `server/activate` 时，此限制即告结束。

服务器必须容忍在 Noise 消息 2 之前收到的使用旧密钥的有效应用消息，因为客户端可能在收到消息 1 之前就已发送这些消息。服务器可以在不处理、不响应的情况下丢弃这些消息。

连接状态（例如带有其缓冲数据的已打开流，或[时间过滤器](#clock-synchronization)）会在重新握手过程中保持；只有会话密钥以及握手本身派生的内容会发生变化。
## 通信

## <a id="communication"></a><a id="section-8"></a>8. Communication

Once the WebSocket connection is established, the client and the server perform an initial handshake before exchanging application data:

在发送初始的 [`server/activate`](#server--client-serveractivate) 之前，服务器不得（MUST NOT）发送其他 Sendspin 消息，但在初始化失败时用来代替 `server/init` 发送的 [`server/error`](#server--client-servererror) 除外。在收到该激活消息之前，客户端不得发送其他 Sendspin 消息，但在初始 Noise 握手完成后，客户端可以（MAY）发送一条加密的 [`client/goodbye`](#client--server-clientgoodbye)。[故障处理](#failure-handling)中定义的静默失败仍会在不发送任何后续消息的情况下关闭连接。加密细节请参见[加密](#encryption)。

The server MUST NOT send other Sendspin messages until it sends the initial [`server/activate`](#server--client-serveractivate), except for [`server/error`](#server--client-servererror) sent in place of `server/init` on an init failure. The client MUST NOT send other Sendspin messages until it receives that activation, except that it MAY send an encrypted [`client/goodbye`](#client--server-clientgoodbye) once the initial Noise handshake has completed. Silent failures defined in [Failure handling](#failure-handling) still close the connection without sending any further message. See [Encryption](#encryption) for cryptographic details.

WebSocket 消息可能跨越多个 RFC 6455 帧。Sendspin 仅在完整的 WebSocket 消息上操作。这种 WebSocket 分片与 Sendspin 的[分片](#fragmentation)是不同的。

WebSocket 控制帧（Ping、Pong、Close；RFC 6455）不是 Sendspin 消息：它们在任何时候都保持有效，不会在 Noise 层被加密，并且 Ping/Pong 是预期的连接存活检测机制。

在字段定义中，`?` 表示可选字段（例如，`field?`: type 表示该字段可以省略）。

所有 JSON 消息都有一个标识消息的 `type` 字段和一个包含消息特定数据的 `payload` 对象。负载结构因消息类型而异，并在下文各消息章节中详细说明。

**消息类型前缀。** 消息 `type` 中 `/` 之前的前缀标识一组消息。`client/` 和 `server/` 指明发送方。`stream/` 涵盖控制从服务器到客户端的二进制信道的消息，`client-stream/` 则涵盖控制从客户端到服务器的二进制信道的消息；这两种信道相互独立，各自拥有独立的生命周期。`group/`、`pair/` 和 `noise/` 表示主题。只有 `client/`、`server/` 和 `client-stream/` 隐含方向；其他每个前缀所对应的方向由各消息的定义给出。

**Message type prefixes:** The prefix before the `/` in a message `type` identifies a group of messages. `client/` and `server/` name the sender. `stream/` groups the messages that control a binary channel from the server to the client, and `client-stream/` those that control a binary channel from the client to the server; the two kinds of channel are independent and have separate lifetimes. `group/`, `pair/`, and `noise/` name a subject. Only `client/`, `server/`, and `client-stream/` imply a direction; for every other prefix each message's definition gives it.

**Forward compatibility:** Clients and servers MUST ignore unrecognized `payload` fields (keys not defined for the message) rather than treating them as an error. Clients and servers MUST NOT send fields the specification does not define for the message, other than the `_`-prefixed [application-specific role](#application-specific-roles) objects a message explicitly permits, or support objects in `client/hello` for advertised application-specific role versions (e.g., `player@_experimental_support`).

Clients and servers MUST ignore JSON messages with an unrecognized `type`, provided the message is a valid JSON object with a `type` string and a `payload` object. They MUST also ignore binary messages whose type they do not implement. These rules apply after the server sends, or the client receives, the initial [`server/activate`](#server--client-serveractivate).

在发送本规范未来修订版所新增功能的消息或字段之前，发送方必须通过角色激活或显式能力协商确认支持。该功能所规定的协商字段不受此要求约束。本规范为现有消息新增的可选信息性字段同样不受此要求约束，前提是较旧的接收方能够在不改变消息含义的情况下忽略它们。未收到错误并不能证明接收方理解或处理了该消息。本规范的未来修订版可以在现有消息中定义较旧接收方可忽略的协商字段。参见[协议演进](#protocol-evolution)。

Before sending messages or fields for a feature added by a future revision of this specification, or a value outside a range or length limit an earlier revision defined, senders MUST confirm support through role activation or explicit capability negotiation. The feature's specified negotiation fields are exempt from this requirement. Optional informational fields added by this specification to existing messages are also exempt if older receivers can ignore them without changing the message's meaning. Not receiving an error does not prove that the receiver understood or acted on the message. Future revisions of this specification MAY define negotiation fields in existing messages that older receivers can ignore. See [Protocol evolution](#protocol-evolution).

Noise authentication and the validation, direction, and sequencing rules for recognized messages still apply. A binary message type the receiver implements is still recognized when its role is inactive. An unrecognized value in a known field follows that field's rules, not the rule for ignoring unrecognized fields.

**Out-of-range values:** A field value in a recognized message that is outside the fixed range or length limit its definition gives is a protocol error: the receiver MUST close the connection. A field or message with its own rule for such a value follows that rule instead.

Message format example:

```json
{
  "type": "stream/start",
  "payload": {
    "server_transmitted": 1234567890,
    "player": {
      "codec": "opus",
      "sample_rate": 48000,
      "channels": 2,
      "bit_depth": 16
    },
    "artwork": {
      "channels": [
        {
          "source": "album",
          "format": "jpeg",
          "width": 800,
          "height": 800
        }
      ]
    }
  }
}
```

WebSocket 二进制消息用于发送 JSON 负载、音频数据块、媒体封面和可视化数据。每条完整的二进制消息恰好承载一条 Noise 传输消息；经 AEAD 解密后，第一个字节是表示消息类型的 uint8。在本规范中，位 0 指最低有效位。

丢弃二进制角色负载的接收方仍必须处理 Noise 消息、遵循下文的分片规则，并执行该角色所要求的消息检查。

### <a id="binary-message-type-structure"></a><a id="section-8.1"></a>8.1. Binary message type structure

The first byte of every decrypted binary message is its **binary message type**. A binary message whose AEAD plaintext is empty is a protocol error: the receiver MUST close the connection. So is a message of type `0` whose body is not a valid UTF-8 JSON object with a `type` string and a `payload` object. Types are assigned from the table below; each role's binary message definitions name the exact types it uses.

| Types | Assignment |
|---|---|
| 0 | JSON 消息主体（UTF-8） |
| 1 | [分片](#fragmentation) |
| 2-3 | 保留供将来使用 |
| 4-7 | 播放器角色 |
| 8-11 | 封面（Artwork）角色 |
| 12-15 | 音源（Source）角色 |
| 16-23 | 可视化（Visualizer）角色 |
| 24-191 | 保留供未来角色使用 |
| 192-255 | 可供[应用特定角色](#application-specific-roles)使用 |

Future roles will be allocated aligned blocks of 4 or 8 types from the reserved 24-191 range.

**Note:** Role versions share the same binary message types (e.g., `player@v1` and `player@v2` both use types 4-7).

### <a id="fragmentation"></a><a id="section-8.2"></a>8.2. Fragmentation

根据 Noise 规范，单条 Noise 传输消息的大小限制为 65535 字节。两种已定义的密码套件均使用 16 字节的 AEAD 认证标签，且消息类型字节占用 AEAD 明文的第一个字节，因此每条 Noise 传输消息的应用负载最多为 65535 − 16 − 1 = 65518 字节。更大的消息必须使用分片消息类型拆分到多条 WebSocket 二进制消息中发送。

**Wire format (inside the AEAD-protected plaintext of each fragment message):**

- 首个分片：`[1][flags][orig_type][data]`
- 后续分片：`[1][flags][data]`

`flags` 是一个 uint8。消息的首个分片会设置位 1，最后一个分片则设置位 0。位 2-7 为保留位，必须为零。

将所有分片的 `data` 拼接起来即可得到原始消息的负载（也就是在类型为 `orig_type` 的非分片消息中，紧随消息类型字节之后的那些字节）。

**约束条件：**

- 每个方向同一时间只能有一个分片消息处于在途状态。发送方必须以最后一个分片结束某个分片消息之后，才能在该方向上发送任何其他二进制消息，无论其是否分片。
- 发送方不应（SHOULD NOT）对能够容纳于单条 Noise 传输消息中的消息进行分片。
- 发送方不得使用 `1` 作为 `orig_type`。

**Receiver behavior:** maintain a single reassembly buffer along with the in-flight `orig_type`. On a first fragment, read `orig_type` from byte 2 and start a new buffer with its `data`; on any other fragment, append its `data` to the buffer. When bit 0 is set, dispatch the buffer as a single message of type `orig_type` and clear it. A receiver MAY close the connection when the concatenated `data` received so far exceeds a limit it chooses. The limit SHOULD be large enough that no valid message it can receive exceeds it.

[忽略规则](#communication)同样适用于分片消息。如果接收方未实现 `orig_type`，它可以丢弃每个分片的 `data`，而不必分配重组缓冲区。但它仍必须对每条 Noise 传输消息进行认证、跟踪分片序列，并执行下文的畸形序列规则。最后一个分片会清除序列状态。被丢弃的消息不会被分发。

**Malformed sequences** are protocol errors; the receiver MUST close the connection. They are: a first fragment received while a fragmented message is in flight, a non-first fragment received with none in flight, a non-fragment binary message received while a fragmented message is in flight, a nonzero reserved flag bit, an `orig_type` of `1`, a fragment missing its `flags` byte, and a first fragment missing its `orig_type` byte.

## <a id="clock-synchronization"></a><a id="section-9"></a>9. Clock synchronization

Clients send `client/time` messages to maintain an accurate mapping between their clock and the server's clock. Clients MUST send them in bursts, sending each message after the reply to the previous one arrives. When a reply does not arrive within a timeout the client chooses, the burst ends there. A burst is **valid** when it has at least 8 messages and none of its replies timed out. Clients MUST feed the filter only from valid bursts, and from each only its measurement with the lowest [`max_error`](#time-filter) above 0. Consecutive bursts MUST start no more than 10 seconds apart. Servers MUST NOT close the connection solely because a client's bursts break these rules. A server MAY drop a `client/time` request while its reply to an earlier `client/time` is still waiting to be sent.

Binary audio chunks contain timestamps in the server's time domain indicating when the audio should be played. Clients MUST use the [time filter](#time-filter) algorithm to translate server timestamps to their local clock for synchronized playback. The time filter is a two-dimensional Kalman filter that tracks both clock offset and drift. The [time-filter](https://github.com/Sendspin/time-filter) repository has a C++ reference implementation.

Each [`server/time`](#server--client-servertime) response provides the four timestamps needed by the filter: the client's transmitted timestamp, the server's received timestamp, the server's transmitted timestamp, and the client's receive time (see [Receive timestamps](#receive-timestamps)). Clients feed these into the [time filter update](#time-filter-update) and use [`compute_client_time`](#time-conversion) to convert server timestamps to local clock values for playback scheduling.

A client whose `player` or `source` role is active MUST NOT send its initial `client/state` until its time filter's `count` is at least 1.

### <a id="time-filter"></a><a id="section-9.1"></a>9.1. Time filter

The time filter estimates `offset`, the server clock minus the client clock, and `drift`, the rate at which `offset` changes. All times are in microseconds, and the filter keeps its state in double-precision floating point.

Each `server/time` response gives one measurement. With `T1` as `client_transmitted`, `T2` as `server_received`, `T3` as `server_transmitted`, and `T4` as the client's receive time for the response (see [Receive timestamps](#receive-timestamps)):

```
measurement = ((T2 - T1) + (T3 - T4)) / 2
max_error   = ((T4 - T1) - (T3 - T2)) / 2
time_added  = T4
```

All four timestamps are integers, and `/ 2` is integer division truncating toward zero. `measurement` is the offset this exchange observed, and `max_error`, half the round-trip delay, is the worst-case error of that offset when the network delays in the two directions differ.

#### <a id="time-filter-parameters"></a><a id="section-9.1.1"></a>9.1.1. Time filter parameters

Clients SHOULD use these parameter values:

| Parameter | Value | Purpose |
|---|---|---|
| `process_std_dev` | 0.0 | Offset random-walk diffusion, in µs per √µs |
| `drift_process_std_dev` | 1e-11 | Drift random-walk diffusion, in 1 per √µs |
| `forget_factor` | 2.0 | Value greater than 1 whose square scales the covariances on a large residual |
| `adaptive_cutoff` | 3.0 | Multiple of `max_error` above which a residual is large |
| `min_samples` | 100 | Value `count` must reach before adaptive forgetting applies |
| `drift_significance_threshold` | 2.0 | Signal-to-noise ratio `drift` must exceed before conversions apply it |
| `max_error_scale` | 0.5 | Scale from `max_error` to the measurement standard deviation |

#### <a id="time-filter-update"></a><a id="section-9.1.2"></a>9.1.2. Time filter update

The filter state is `offset`, `drift`, the offset variance `P_oo`, the offset-drift covariance `P_od`, the drift variance `P_dd`, `last_update`, `count`, and `use_drift`. A new filter starts with `P_oo` at infinity, `use_drift` false, and every other value at 0.

For each measurement:

1. If `time_added <= last_update` or `max_error <= 0`, discard the measurement. Otherwise set `dt = time_added - last_update` and `last_update = time_added`.
2. Set the measurement variance `R = (max_error_scale * max_error)^2`.
3. If `count` is 0, set `offset = measurement`, `P_oo = R`, `drift = 0`, and `count = 1`, and skip the remaining steps.
4. If `count` is 1, set `drift = (measurement - offset) / dt` and `P_dd = (P_oo + R) / dt^2`, then `offset = measurement`, `P_oo = R`, and `count = 2`, and skip the remaining steps.
5. Predict from the current state:
   ```
   offset_p = offset + drift * dt
   P_oo_p   = P_oo + 2 * P_od * dt + P_dd * dt^2 + process_std_dev^2 * dt
   P_od_p   = P_od + P_dd * dt
   P_dd_p   = P_dd + drift_process_std_dev^2 * dt
   ```
6. Set the residual `y = measurement - offset_p`. If `count < min_samples`, increment `count`. Otherwise, if `|y| > adaptive_cutoff * max_error`, multiply `P_oo_p`, `P_od_p`, and `P_dd_p` by `forget_factor^2`.
7. Correct the state:
   ```
   S      = P_oo_p + R
   K_o    = P_oo_p / S
   K_d    = P_od_p / S
   offset = offset_p + K_o * y
   drift  = drift + K_d * y
   P_oo   = P_oo_p - K_o * P_oo_p
   P_od   = P_od_p - K_d * P_oo_p
   P_dd   = P_dd_p - K_d * P_od_p
   ```
8. Set `use_drift` to whether `drift^2 > drift_significance_threshold^2 * P_dd`.

`sqrt(P_oo)` is the standard deviation of the offset estimate in microseconds.

#### <a id="time-conversion"></a><a id="section-9.1.3"></a>9.1.3. Time conversion

With `d` as `drift` when `use_drift` is true and 0 otherwise:

```
compute_server_time(t_client) = t_client + round(offset + d * (t_client - last_update))
compute_client_time(t_server) = round((t_server - offset + d * last_update) / (1 + d))
```

`round` rounds to the nearest integer, with halves rounded away from zero. Apart from rounding, `compute_client_time` is the inverse of `compute_server_time`.

### <a id="transmit-timestamps"></a><a id="section-9.2"></a>9.2. Transmit timestamps

在该时刻之后累积的延迟——传输层发送缓冲、仍在途中的更早的分片消息、链路争用——不会体现在该值中，而是被客户端观测为网络延迟。

测量传输时间的客户端会在消息对应用可用的那一刻获取该消息的 `arrival` 时间：即 AEAD 解密之后；对于分片消息，则是重组之后。因此，这一测量的两端都位于应用边界上。
## 核心消息
本节描述了建立客户端与服务器之间通信的基础消息。这些消息处理初始握手、持续的时钟同步、流生命周期管理以及基于角色的状态更新和命令。

### <a id="receive-timestamps"></a><a id="section-9.3"></a>9.3. Receive timestamps

A receiver's receive time for a message is when the message's last byte arrived at the transport; for a [fragmented](#fragmentation) message, the last byte of its final fragment. This applies to the server's `server_received`, the client's receive time for [`server/time`](#server--client-servertime), and the player's `arrival` for audio chunks. Receivers SHOULD take it as close to that arrival as their transport permits, and MUST NOT take it later than when their WebSocket implementation delivers the WebSocket message carrying that last byte.

## <a id="core-messages"></a><a id="section-10"></a>10. Core messages
This section describes the fundamental messages that establish communication between clients and the server. These messages handle initial handshakes, ongoing clock synchronization, stream lifecycle management, and role-based state updates and commands.

WebSocket 保留每个方向内的消息顺序，但相反方向的消息可能会交错。客户端必须按传递顺序处理 `stream/start`、`stream/clear` 和 `stream/end`，即使在丢弃角色数据时也是如此。服务器同样必须按传递顺序处理 `client-stream/start` 和 `client-stream/end`。

### 客户端 → 服务器：`client/init`

WebSocket preserves message order within each direction, but messages in opposite directions can cross. Clients MUST process `stream/start`, `stream/clear`, and `stream/end` in delivery order, even when discarding role data. Servers MUST likewise process `client-stream/start` and `client-stream/end` in delivery order. The server MUST send `server/command`, `server/state`, and `group/update` messages, together with any earlier `server/activate` it has not yet sent, ahead of any binary role data it has not started transmitting.

### <a id="client--server-clientinit"></a><a id="section-10.1"></a>10.1. Client → Server: `client/init`

`version`（此处以及 [`server/init`](#server--client-serverinit) 中）是一个精确匹配字段，用于命名发送方使用的单一核心消息格式，而不是最低支持版本。在本规范下，双方都发送 `1`，并在遇到任何其他值时中止握手（请参阅[故障处理](#failure-handling)）。未来在[协议演进](#protocol-evolution)下需要新核心版本的修订版将使用新值并定义其协商方式。

- `client_id`: string - client's static public key (43-character base64url-encoded Curve25519, no padding). See [Identities](#identities). Persistent across reconnections so servers can associate clients with previous connections (e.g., remembering group membership, settings, playback queue)
- `version`: integer - version of the core message format that the client implements (independent of role versions). MUST be `1`
- `suite`: '25519_ChaChaPoly_SHA256' | '25519_AESGCM_SHA256' - Noise cipher suite the client picked for this connection. See [Cipher suites](#cipher-suites)

`version` (here and in [`server/init`](#server--client-serverinit)) is an exact-match field naming the single core message format the sender speaks, not a minimum-supported version. Under this specification both sides send `1` and abort the handshake on any other value (see [Failure handling](#failure-handling)). A future revision that requires a new core version under [Protocol evolution](#protocol-evolution) will use a new value and define how it is negotiated.

### <a id="server--client-serverinit"></a><a id="section-10.2"></a>10.2. Server → Client: `server/init`

- `server_id`：字符串 - 服务器的静态公钥（43 个字符的 base64url 编码 Curve25519，无填充）。请参阅[身份](#identities)
- `version`：整数（必须为 `1`） - 服务器实现的核心消息格式版本（独立于角色版本）

### 客户端 ↔ 服务器：`noise/handshake`

- `server_id`: string - server's static public key (43-character base64url-encoded Curve25519, no padding). See [Identities](#identities)
- `version`: integer - version of the core message format that the server implements (independent of role versions). MUST be `1`

### <a id="client--server-noisehandshake"></a><a id="section-10.3"></a>10.3. Client ↔ Server: `noise/handshake`

每个 Noise 握手消息内部携带的加密有效载荷是一个 UTF-8 JSON 对象：

- **Noise 消息 1 有效载荷**（服务器 → 客户端）： 
  - `psk_id`：字符串 - 从 PSK 派生的 43 个字符的 base64url 编码 SHA-256 哈希。客户端在处理消息 2 之前使用它来选择 PSK；消息 1 有效载荷无需 PSK 即可解密（请参阅[预共享密钥](#pre-shared-key)）。
  - `psk_category`：'lt' | 'pr' | 'sn' - 服务器使用引用的 PSK 的类别：长期、配对或 Sentinel。客户端仅在不同类别下持有的 `psk_id` 会导致查找未命中（请参阅[预共享密钥](#pre-shared-key)）。这些代码共享一个长度，因此加密有效载荷的长度与类别无关。
- **Noise 消息 2 有效载荷**（客户端 → 服务器）：空对象，即字面上的两个字节 `{}`（不是零长度的 Noise 有效载荷）

格式错误的内部握手有效载荷（不是上述形状的有效 UTF-8 JSON，包括 `psk_category` 超出三个定义代码的情况）属于[静默故障](#failure-handling)，并会关闭 WebSocket。

- **Noise message 1 payload** (server → client): 
  - `psk_id`: string - 43-character base64url-encoded SHA-256 hash derived from the PSK. Used by the client to select the PSK before processing message 2; the message-1 payload is decryptable without the PSK (see [Pre-shared key](#pre-shared-key))
  - `psk_category`: 'lt' | 'pr' | 'sn' - the category the server is using the referenced PSK as: long-term, pairing, or Sentinel. A `psk_id` the client holds only under a different category is a lookup miss (see [Pre-shared key](#pre-shared-key)). The codes share one length, so the encrypted payload's length is independent of the category
- **Noise message 2 payload** (client → server): the empty object as the literal two bytes `{}` (not a zero-length Noise payload)

相同的 `noise/handshake` 消息用于带内[重新握手](#re-handshake)：此时这两条消息作为普通的加密 JSON 消息（二进制消息，消息类型 `0`）传输，而不是裸 Noise 字节。Noise 消息 2 仍然在重新握手前的传输密钥下加密；握手完成后每一方发送的第一条二进制消息使用新密钥。

### 服务器 → 客户端：`server/error`

当服务器无法接受客户端的 [`client/init`](#client--server-clientinit) 时，由服务器代替 [`server/init`](#server--client-serverinit) 发送。服务器在发送后关闭连接。请参阅[故障处理](#failure-handling)。

### <a id="server--client-servererror"></a><a id="section-10.4"></a>10.4. Server → Client: `server/error`

Sent by the server in place of [`server/init`](#server--client-serverinit) when it cannot accept the client's [`client/init`](#client--server-clientinit). The server closes the connection after sending. See [Failure handling](#failure-handling).

- `reason`: string - one of:
  - `'unsupported_version'` - the client's `version` is not one the server implements
  - `'unsupported_suite'` - the client's `suite` is not one the server implements
  - `'malformed'` - `client/init` is not valid JSON of the defined shape

### <a id="server--client-serverhello"></a><a id="section-10.5"></a>10.5. Server → Client: `server/hello`

### 客户端 → 服务器：`client/hello`

- `name`: string - friendly name of the server, [plain text](#definitions). MUST be at most 64 bytes in UTF-8
- `languages?`: string[] - list of 1-8 [BCP 47](https://www.rfc-editor.org/info/bcp47) language tags in descending operator preference (e.g., `["ca", "es", "en"]`) - a hint about the languages the operator understands, informing any operator-facing output. Each tag MUST be at most 35 bytes in UTF-8
- `source@v1_support?`: object - required if the server supports the `source@v1` role, absent otherwise ([see server-side source@v1 support object details](#server--client-serverhello-sourcev1-support-object))

### <a id="client--server-clienthello"></a><a id="section-10.6"></a>10.6. Client → Server: `client/hello`

- `name`：字符串 - 客户端的友好名称
- `device_info?`：对象 - 有关设备的可选信息
  - `product_name?`：字符串 - 设备型号/产品名称
  - `manufacturer?`：字符串 - 设备制造商名称
  - `software_version?`：字符串 - 客户端的软件版本（不是 Sendspin 版本）
  - `mac_address?`：字符串 - 打开连接的网络接口的 MAC 地址，小写冒号分隔格式（例如 `aa:bb:cc:dd:ee:ff`）
- `supported_roles`：字符串数组 - 客户端支持的带版本角色（例如 `player@v1`、`controller@v1`）。定义的带版本角色包括：
  - `player@v1` - 输出音频
  - `source@v1` - 从本地输入捕获音频并将其流式传输到服务器
  - `controller@v1` - 控制当前组
  - `metadata@v1` - 显示描述当前播放音频的文本元数据
  - `artwork@v1` - 显示封面图片
  - `visualizer@v1` - 可视化音频
  - `color@v1` - 接收从当前音频派生的颜色
- `player@v1_support?`：对象 - 如果列出了 `player@v1` 则必需，否则省略（[请参阅 player@v1 支持对象细节](#client--server-clienthello-playerv1-support-object)）
- `source@v1_support?`：对象 - 如果列出了 `source@v1` 则必需，否则省略（[请参阅 source@v1 支持对象细节](#client--server-clienthello-sourcev1-support-object)）
- `visualizer@v1_support?`：对象 - 如果列出了 `visualizer@v1` 则必需，否则省略（[请参阅 visualizer@v1 支持对象细节](#client--server-clienthello-visualizerv1-support-object)）
- `supported_pair_methods`：对象 - 此客户端当前提供的配对方法，按方法标识符作为键，每个值为一个[配对方法描述符](#client--server-clienthello-pair-method-descriptor)。每个客户端至少提供配对 PSK 方法，并且最多可以列出一个配对码方法（请参阅[配对](#pairing)）。
- `unpaired_access`：对象 - 此客户端当前是否允许[未配对访问](#unpaired-access)
  - `enabled`：布尔值

当角色版本定义支持对象时，其在 `client/hello` 或 `server/hello` 中的键是角色版本标识符后跟 `_support`（例如 `player@v1_support`、`player@v2_support`）。特定于应用的角色或角色版本遵循相同的模式（例如 `_myapp_display@v1_support`、`player@_experimental_support`）。

- `name`: string - friendly name of the client, [plain text](#definitions). MUST be at most 64 bytes in UTF-8. A client can let servers change it with [`'set_name'`](#server--client-servercommand)
- `device_info?`: object - optional information about the device. Each string is [plain text](#definitions) and MUST be at most 64 bytes in UTF-8
  - `product_name?`: string - device model/product name
  - `manufacturer?`: string - device manufacturer name
  - `software_version?`: string - software version of the client (not the Sendspin version)
  - `mac_address?`: string - MAC address of the network interface the connection is opened on, in lowercase colon-separated form (e.g., `aa:bb:cc:dd:ee:ff`)
- `supported_roles`: string[] - versioned roles supported by the client (e.g., `player@v1`, `controller@v1`). Defined versioned roles are:
  - `player@v1` - outputs audio
  - `source@v1` - captures audio from a local input and streams it to the server
  - `controller@v1` - controls the current group
  - `metadata@v1` - displays text metadata describing the currently playing audio
  - `artwork@v1` - displays artwork images
  - `visualizer@v1` - visualizes audio
  - `color@v1` - receives colors derived from the current audio
- `player@v1_support?`: object - required if `player@v1` is listed, absent otherwise ([see player@v1 support object details](#client--server-clienthello-playerv1-support-object))
- `visualizer@v1_support?`: object - required if `visualizer@v1` is listed, absent otherwise ([see visualizer@v1 support object details](#client--server-clienthello-visualizerv1-support-object))
- `supported_pair_methods`: object - pairing methods this client currently offers, keyed by method identifier, each value a [pair-method descriptor](#client--server-clienthello-pair-method-descriptor). Every client offers at least the pairing PSK method (see [Pairing](#pairing))
- `unpaired_access`: object - whether this client currently admits [unpaired access](#unpaired-access)
  - `enabled`: boolean - true if the client currently admits unpaired access

When a role version defines a support object, its key in `client/hello` or `server/hello` is the [role-version identifier](#role-versioning) followed by `_support` (e.g., `player@v1_support`, `player@v2_support`). [Application-specific roles](#application-specific-roles) or role versions follow the same pattern in `client/hello` (e.g., `_myapp_display@v1_support`, `player@_experimental_support`).

声明服务器在此连接上的当前用途。作为加密消息（二进制消息，消息类型 `0`）发送。可以重新发送以更改活动集、活动角色或配对参数，需遵守激活和配对规则。

A `client/hello` MUST NOT nest deeper than 10 levels, where the root object is level 1 and each nested object or array adds one, and MUST NOT exceed 16384 bytes of UTF-8 JSON. Servers MUST NOT reject a `client/hello` for its depth or size within these limits and MAY close the connection on one that exceeds them.

### <a id="server--client-serveractivate"></a><a id="section-10.7"></a>10.7. Server → Client: `server/activate`

服务器可以合法声明的活动集受 [Noise 握手](#encryption) 期间匹配的 PSK 限制：

- `activities`: ('playback' | 'pairing')[] - the set of currently-active purposes on this connection. MAY be empty. Members are unordered and unique
- `active_roles?`: string[] - versioned roles that are active for this client (e.g., `player@v1`, `controller@v1`), required on the first `server/activate`. Persists across subsequent `server/activate` messages that omit it. MUST be empty on connections not capable of playback (see below). A client treats a first `server/activate` that omits it as carrying an empty `active_roles`
- `pairing?`: object - parameters of the pairing attempt this activation admits, required if `'pairing'` is in `activities`, absent otherwise. A client ignores this field when `activities` does not include `'pairing'`
  - `method`: 'dynamic_pairing_code' | 'pairing_psk' | 'static_pairing_code' - pairing method the server picked, drawn from the client's `supported_pair_methods`
  - `format?`: 'digits' | 'qr_code' - the dynamic [emission format](#dynamic-pairing-code-flow), drawn from the client's `dynamic_pairing_code` descriptor, required if `method` is `'dynamic_pairing_code'`, absent otherwise. The server selects `'qr_code'` only when its operator interface can scan a QR code

The activity sets the server may legitimately declare are constrained by which PSK matched during the [Noise handshake](#encryption):

| PSK matched | Allowed activity sets |
|---|---|
| [长期 PSK](#definitions) | `[]` 或 `['playback']` |
| [配对 PSK](#definitions) | `[]`、`['pairing']`、`['playback']`¹、`['playback', 'pairing']`¹ |
| [Sentinel PSK](#pre-shared-key) | `[]`、`['pairing']`、`['playback']`¹、`['playback', 'pairing']`¹ |

¹ 仅当客户端启用了[未配对访问](#unpaired-access)时。

当 `'pairing'` 在 `activities` 中时，当且仅当匹配的 PSK 是[配对 PSK](#definitions) 时，`pairing.method` 必须为 `'pairing_psk'`，并且必须是客户端 [`supported_pair_methods`](#client--server-clienthello) 中存在的方法。

**Playback-capable connections:** A connection is **playback-capable** when its `activities` extended with `'playback'` are an allowed set for the matched PSK; a connection already declaring `'playback'` is therefore playback-capable exactly when its `activities` are an allowed set. Only a playback-capable connection MAY carry a non-empty `active_roles`, and it MAY do so even when `'playback'` is not currently in `activities`. The client re-evaluates this constraint on every `server/activate` against the persisted `active_roles`: if a later activation changes `activities` so the connection is no longer playback-capable without explicitly sending `active_roles`, the persisted roles are treated as empty rather than the message rejected.

`server/activate` is **admissible** when it satisfies the constraints above. When one is not admissible, the client rejects it, selecting the response by the first rule that applies:

- If the session is [unpaired](#definitions), the client does not have [unpaired access](#unpaired-access) enabled, and enabling unpaired access would make the activation admissible - close the connection with [`client/goodbye`](#client--server-clientgoodbye) reason `'pairing_required'`.
- If `activities` is not an allowed set for the matched PSK, or `active_roles` is non-empty on a connection that is not playback-capable - close the connection with [`client/goodbye`](#client--server-clientgoodbye) reason `'unauthorized'`.
- If `'pairing'` is in `activities` with a `pairing.method` the matched PSK disallows or the client does not currently offer, or a `pairing.format` the client does not currently offer - reply with [`pair/abort`](#client--server-pairabort) reason `'method_not_supported'`, leaving the connection open.

**Worked example (`'pairing_required'`):** A Sentinel-keyed connection to a client with unpaired access disabled receives `activities: ['playback']` and `active_roles: ['player@v1']`. Under a hypothetical `unpaired_access: enabled`, `['playback']` would be an allowed set for the Sentinel PSK and the connection would be playback-capable, so the activation would be admissible: the client closes with `'pairing_required'`.

Servers SHOULD declare the minimal set of activities that reflects the connection's current purpose, and drop an activity as soon as that purpose ends. Admission between competing connections is decided by the highest-ranked declared activity (see [Multiple servers](#multiple-servers-server-initiated)), so keeping an unused activity declared would degrade multi-server cooperation. A server SHOULD declare `'playback'` while the client's group is playing or while it wants the client's `source` to stream, whatever roles are active, and drop it once neither is the case, not at a track change or while the client moves to another playing group.

服务器通常激活客户端每个角色的[首选](#priority-and-activation)版本，但可以自行决定省略某个角色（例如，基于会话是否已配对、部署上下文或操作员策略）。因此，需要检查 `active_roles` 以确定客户端在此会话上实际可以使用的内容。

角色删除包括从 `active_roles` 中显式删除、当连接不再具备播放能力时隐式删除，以及替换活动角色版本。

Before a `server/activate` removes a server-to-client stream role (`player`, `artwork`, `visualizer`, or an application-specific role with such a stream), the server MUST send [`stream/end`](#server--client-streamend) for that role if its stream is active. Before a `server/activate` drops `'playback'` from `activities`, the server MUST send `stream/end` for the `player` and `visualizer` streams if they are active. If the first activation after a [re-handshake](#re-handshake) will remove such a role or drop `'playback'`, the server MUST send any required `stream/end` before starting the re-handshake.

应用 `server/activate` 时，客户端必须：

- For every removed server-to-client stream role, stop its remaining output, clear its buffers, and release temporary output effects applied by that role, such as ducking. This applies even if an earlier `stream/end` allowed buffered data to finish playing.
- For every removed role with an open client-to-server stream (`source`, or an application-specific role with such a stream), stop sending its binary data and send [`client-stream/end`](#client--server-client-streamend) for that role.
- For every removed role that defines a [`server/state`](#server--client-serverstate) object (`metadata`, `color`, `controller`, or an application-specific role), immediately discard the current state and any pending scheduled update. No preceding `server/state` is required.

保持活动且版本相同的角色的状态不变。

Servers MUST ignore inactive-role objects in `client/state` and `client/command`, leaving their values unvalidated, without closing solely for their presence, since the client may not yet have received the role removal. Servers MUST discard binary messages whose type is assigned only to inactive roles. Client-level fields and objects for active roles are processed normally.

Clients MUST ignore inactive-role objects in `stream/start`, `server/state`, and `server/command`, leaving their values unvalidated, and MUST discard binary messages whose type is assigned only to inactive roles. Other fields and objects for active roles are processed normally.

### <a id="client--server-clienttime"></a><a id="section-10.8"></a>10.8. Client → Server: `client/time`

将当前内部时钟时间戳（以微秒为单位）发送到服务器。
收到后，服务器响应一条 [`server/time`](#server--client-servertime) 消息，包含[时间过滤器](#clock-synchronization)的计时信息。

- `client_transmitted`：整数 - 客户端内部时钟时间戳，以微秒为单位

### <a id="server--client-servertime"></a><a id="section-10.9"></a>10.9. Server → Client: `server/time`

对 [`client/time`](#client--server-clienttime) 消息的响应，包含[时间过滤器](#clock-synchronization)的时间戳。

为了同步，所有计时均相对于服务器的单调时钟。这些时间戳具有微秒精度，不一定基于纪元时间。

- `client_transmitted`：整数 - 在 `client/time` 消息中接收到的客户端内部时钟时间戳
- `server_received`：整数 - 服务器接收 `client/time` 消息的时间戳，以微秒为单位
- `server_transmitted`：整数 - 服务器传输此消息的时间戳，以微秒为单位

### <a id="client--server-clientstate"></a><a id="section-10.10"></a>10.10. Client → Server: `client/state`

The client sends state updates to the server. Contains client-level state and role-specific state objects.

Sent once the client is ready to report its operational status (`available`), and whenever any state changes thereafter. A client whose `player` or `source` role is active sends its initial `client/state` only after it has established [clock synchronization](#clock-synchronization). When a role that defines a state object becomes active in `active_roles`, the client MUST send an update that includes that role's object. The server MUST NOT send that role's binary data until it has received that object. For a role that defines no state object, the client's initial `client/state` opens its binary data instead. On reactivation, such roles use the latest reported `available` without requiring a new `client/state`.

`active_roles` 非空的客户端会发送初始 `client/state`，即使其角色均未定义状态对象。

Every message MUST carry `available` and the full state of the `client` object and each role object it includes. Omitting an object leaves its state unchanged.

- `available`: boolean - whether the client is available to participate in Sendspin playback
  - `true` - the client is operational and ready to participate in playback
  - `false` - the client is in use by an external system and will not yield to Sendspin on request. See [External source handling](#external-source-handling)
- `client?`: object - client-level state. A client that supports a client-level command MUST include it in its initial `client/state`; other clients omit it
  - `supported_commands`: string[] - client-level commands the server MAY send in [`server/command`](#server--client-servercommand) on this connection, subset of: `'set_name'`, empty when the client accepts none. Servers MUST ignore entries they do not recognize
  - `name`: string - current friendly name of the client, [plain text](#definitions). MUST be at most 64 bytes in UTF-8
- `player?`: object - only if the `player` role is active ([see player state object details](#client--server-clientstate-player-object))
- `source?`: object - only if the `source` role is active ([see source state object details](#client--server-clientstate-source-object))
- `artwork?`: object - only if the `artwork` role is active ([see artwork state object details](#client--server-clientstate-artwork-object))
- `visualizer?`: object - only if the `visualizer` role is active ([see visualizer state object details](#client--server-clientstate-visualizer-object))

[特定于应用的角色](#application-specific-roles)也可以在此消息中包含对象（以 `_` 开头的键）。

### <a id="external-source-handling"></a><a id="section-10.11"></a>10.11. External source handling

客户端可以被非 Sendspin 活动接管（播放其他媒体、另一种协议、HDMI 输入等）。其报告方式取决于它是否仍会根据请求让出给 Sendspin。

更改本地可用性本身不会结束服务器到客户端的流。客户端在不可用时必须继续处理 `stream/start`、`stream/clear` 和 `stream/end`，因为这些消息可能是在服务器收到可用性更新之前发送的。

#### <a id="interruptible-activity-client-stays-available"></a><a id="section-10.11.1"></a>10.11.1. Interruptible activity (client stays available)

如果外部活动可以随时被 Sendspin 中断，客户端应当保持 `available: true`，以便服务器可以接管它。

为了在执行非 Sendspin 活动时停止参与其组的播放，客户端可以使用 [`client/leave`](#client--server-clientleave) 离开其当前组。这仅在组的 `playback_state` 为 `'playing'` 时需要：停止组中的客户端通过留下保持其分组，并且稍后的播放仍可能接管它。

#### <a id="non-interruptible-activity-client-becomes-unavailable"></a><a id="section-10.11.2"></a>10.11.2. Non-interruptible activity (client becomes unavailable)

当客户端报告 `available: false` 时，表示客户端正被外部系统使用（例如，不同的音频源、HDMI 输入或本地媒体播放），并且在返回 `available: true` 之前不会参与此服务器的 Sendspin 播放。

客户端应当仅在不会让出给 Sendspin 时报告 `available: false`，并且应当在其再次愿意被接管时尽快返回 `available: true`。

#### <a id="server-behavior-when-a-client-becomes-unavailable-available-false"></a><a id="section-10.11.3"></a>10.11.3. Server behavior when a client becomes unavailable (`available: false`)

A client becomes unavailable when it reports `available: false`, including in its initial `client/state`.

If the client is in a multi-client group:
1. Remember the client's current group as its **previous group** (see [switch command cycle](#switch-command-cycle))
2. Move the client to a new solo group (stopped)
   - Send [`group/update`](#server--client-groupupdate) with the new group information
   - Send [`stream/end`](#server--client-streamend) for all active streams, if any

如果客户端已经在单人组中：
- 停止播放并为所有活动流发送 [`stream/end`](#server--client-streamend)（如果有）
- 如果 `playback_state` 尚未为 `'stopped'`，发送报告 `playback_state: 'stopped'` 的 [`group/update`](#server--client-groupupdate)

When a client returns to `available: true`, the server MUST NOT auto-rejoin it to its previous group or restart playback. The client remains in the solo group until the server groups it for another reason, such as an explicit [`'switch'`](#switch-command-cycle), an operator action, or a start of playback that includes it.

### <a id="client--server-clientcommand"></a><a id="section-10.12"></a>10.12. Client → Server: `client/command`

The client sends commands to the server. Contains command objects based on the client's active roles.

- `controller?`：对象 - 仅当 `controller` 角色活动时（[请参阅控制器命令对象细节](#client--server-clientcommand-controller-object)）

[特定于应用的角色](#application-specific-roles)也可以在此消息中包含对象（以 `_` 开头的键）。

### <a id="client--server-clientleave"></a><a id="section-10.13"></a>10.13. Client → Server: `client/leave`

离开客户端的当前组。无有效载荷字段。

当客户端不再想参与其组的播放时发送此消息，例如在执行[可中断的非 Sendspin 活动](#interruptible-activity-client-stays-available)时。

The server handles it as [when the client becomes unavailable](#server-behavior-when-a-client-becomes-unavailable-available-false): the client ends up in a solo group with playback stopped, and the server then treats it as a client that returned to `available: true`. Unlike becoming unavailable, a leave ends no stream by itself. Each stream continues or ends as it would for any client in the new solo group.

### <a id="server--client-serverstate"></a><a id="section-10.14"></a>10.14. Server → Client: `server/state`

The server sends state updates to the client. Contains role-specific state objects.

每条消息必须携带其包含的每个角色对象的完整状态。省略角色对象会使该角色的状态保持不变，并保持任何待处理的计划更新。对于 `metadata` 和 `color` 对象，未来的 `timestamp` 会延迟状态生效的时间（请参阅 [`metadata`](#scheduled-metadata-updates) 和 [`color`](#scheduled-color-updates) 的计划更新）。

在 `server/activate` 添加或重新添加定义 `server/state` 对象的角色后，服务器必须迅速发送包含该角色当前状态的 `server/state`。在能够提供该角色定义的完整状态对象之前，服务器不得激活此类角色，并且如果不再能够提供，则必须停用该角色。

服务器必须迅速报告活动角色的 `server/state` 对象的更改。计划更新生效和播放进度推进不需要新消息。

在连接上为角色发送的第一个 `server/state`，以及在该角色重新添加到 `active_roles` 之后的第一个，如果角色对象具有 `timestamp`，则必须携带过去或现在的 `timestamp`，以便在任何计划更新跟随之前使客户端保持最新。

- `metadata?`：对象 - 仅当 `metadata` 角色活动时（[请参阅元数据状态对象细节](#server--client-serverstate-metadata-object)）
- `controller?`：对象 - 仅当 `controller` 角色活动时（[请参阅控制器状态对象细节](#server--client-serverstate-controller-object)）
- `color?`：对象 - 仅当 `color` 角色活动时（[请参阅颜色状态对象细节](#server--client-serverstate-color-object)）

[特定于应用的角色](#application-specific-roles)也可以在此消息中包含对象（以 `_` 开头的键）。

### <a id="server--client-servercommand"></a><a id="section-10.15"></a>10.15. Server → Client: `server/command`

The server sends commands to the client. Contains a client-level command object and role-specific command objects.

- `client?`: object - a client-level command
  - `command`: 'set_name' - MUST be listed in `supported_commands` from the latest `client` object the server received in [`client/state`](#client--server-clientstate); commands absent from the client's current `supported_commands` are ignored by the client
  - `name?`: string - new friendly name of the client, [plain text](#definitions), required if `command` is `'set_name'`, absent otherwise. MUST be at most 64 bytes in UTF-8
- `player?`: object - only if the `player` role is active ([see player command object details](#server--client-servercommand-player-object))
- `source?`: object - only if the `source` role is active ([see source command object details](#server--client-servercommand-source-object))

[特定于应用的角色](#application-specific-roles)也可以在此消息中包含对象（以 `_` 开头的键）。

**Name:** `'set_name'` renames the client. The client MUST persist the new name across reboots and server reconnections and report it in `name` on every connection where it sends `client/state`. The latest reported `name` replaces the `name` from [`client/hello`](#client--server-clienthello), and the client uses it from then on in `client/hello`. A server SHOULD send `'set_name'` only when its operator changes the name. A client that holds a [pairing record](#pairing-records) MUST NOT list `'set_name'` on an [unpaired session](#definitions). A client that holds none MAY list it there, until it is paired. The server learns the client-level commands from `client/state`, so it can rename a client only on a connection where it has activated at least one role.

### <a id="server--client-streamstart"></a><a id="section-10.16"></a>10.16. Server → Client: `stream/start`

为一个或多个角色启动流。如果为已经具有活动流的角色发送，则更新流配置而不结束流。每个角色定义如何处理在先前配置下接收的数据。

- `server_transmitted`：整数 - 服务器传输此消息的时间戳，以微秒为单位
- `player?`：对象 - 仅当 `player` 角色活动时（[请参阅播放器对象细节](#server--client-streamstart-player-object)）
- `artwork?`：对象 - 仅当 `artwork` 角色活动时（[请参阅封面对象细节](#server--client-streamstart-artwork-object)）
- `visualizer?`：对象 - 仅当 `visualizer` 角色活动时（[请参阅可视化器对象细节](#server--client-streamstart-visualizer-object)）

[特定于应用的角色](#application-specific-roles)也可以在此消息中包含对象（以 `_` 开头的键）。

The server MUST NOT send `stream/start` unless the latest [`client/state`](#client--server-clientstate) it has received reports `available: true`, and MUST NOT include the `player` or `visualizer` object unless `'playback'` is in the connection's `activities`.

On a connection without `'playback'`, the client MUST ignore the `player` and `visualizer` objects in `stream/start`, leaving their values unvalidated, and discard player audio and visualization data.

每个角色的流配置源自客户端关于自身的报告：[`client/hello`](#client--server-clienthello) 中角色的支持对象用于恒定功能，以及角色的 [`client/state`](#client--server-clientstate) 对象用于客户端可能在连接期间更改的流配置字段（每个角色可能同时定义两者）。在定义 `client/state` 对象的角色添加或重新添加到 `active_roles` 后，服务器必须等待激活所需的 [`client/state`](#client--server-clientstate) 更新，然后再启动该角色的流，以免从陈旧状态开始。当 `client/state` 在角色的流处于活动状态时更改角色的流配置字段时，服务器重新派生流配置，如果发生更改，则发送带有新配置的 `stream/start`。当该角色没有活动流时，服务器不得作为响应启动一个；更新的状态适用于它为该角色启动的下一个流。

客户端可以更改其流配置字段以适应不断变化的网络条件、CPU 限制或显示要求。服务器为每个客户端维护单独的编码，允许同一组内存在异构设备功能。

### <a id="server--client-streamclear"></a><a id="section-10.17"></a>10.17. Server → Client: `stream/clear`

Clients MUST clear buffers for the specified roles without ending their streams. Used for seek operations and track jumps (switching to a different track without stopping the stream). With `from_timestamp`, it clears only the data from that time on, for example to mix an announcement into the music or to change a next track that was already buffered.

当没有目标流处于活动状态时，服务器不得发送此消息。

- `server_transmitted`: integer - timestamp that the server transmitted this message in microseconds
- `from_timestamp?`: integer - server clock time in microseconds. If present, clients keep the buffered data before this time and clear only the data at or after it, as each targeted role defines
- `roles?`: string[] - non-empty list of roles to clear: [`'player'`](#server--client-streamclear-player), [`'visualizer'`](#server--client-streamclear-visualizer), or both. Every listed role MUST have an active stream. If omitted, clears all active player and visualizer streams

[特定于应用的角色](#application-specific-roles)也可以包含在此数组中（名称以 `_` 开头）。

### <a id="server--client-streamend"></a><a id="section-10.18"></a>10.18. Server → Client: `stream/end`

结束一个或多个角色的流。一旦发送或接收此消息，双方必须将目标流视为非活动状态，即使缓冲输出继续。

对于每个指定的角色，客户端必须停止输出并清除其缓冲区，除非该角色显式定义了不同的完成行为。在这种情况下，客户端必须遵循角色的规则，例如完成缓冲数据的播放。

For roles following a media queue, this message is expected to be sent when the group pauses, or when playback is over and the queue is empty. Specifically:

- **曲目转换**（一首曲目结束，下一首自然开始）：不应发送流命令，除了 `stream/start` 用于更新现有流配置。流继续不间断以支持无缝播放和服务器插入的淡入淡出。
- **搜索**（跳转到当前曲目内的位置）：改为发送 `stream/clear`。
- **曲目跳转**（跳到不同曲目）：与搜索相同处理，发送 `stream/clear` 而不是 `stream/end`。从概念上讲，整个队列是单个连续流。

在这些情况下，服务器不得发送 `stream/end`，因为它表示实际播放终止，导致客户端完全停止输出而不是继续播放。

When a group pauses, the server MUST end the active `player` and `visualizer` streams, but not the `artwork` stream, and MUST send a new `stream/start` when playback resumes.

The server MUST NOT send this message when no server-to-client streams are active.

- `roles?`: string[] - non-empty list of roles to end streams for (`'player'`, `'artwork'`, `'visualizer'`). Every listed role MUST have an active stream. If omitted, ends all active streams

[特定于应用的角色](#application-specific-roles)也可以包含在此数组中（名称以 `_` 开头）。

### <a id="client--server-client-streamstart"></a><a id="section-10.19"></a>10.19. Client → Server: `client-stream/start`

Starts a client-to-server stream for one or more roles. If sent for a role whose stream is open, updates the stream configuration without ending the stream.

- `source?`: object - only if the `source` role is active ([see source object details](#client--server-client-streamstart-source-object))

[Application-specific roles](#application-specific-roles) MAY also include objects in this message (keys starting with `_`).

### <a id="client--server-client-streamend"></a><a id="section-10.20"></a>10.20. Client → Server: `client-stream/end`

Ends the client-to-server stream for one or more roles.

- `roles?`: string[] - non-empty list of roles to end streams for ([`'source'`](#client--server-client-streamend-source)). If omitted, ends all open client-to-server streams

[Application-specific roles](#application-specific-roles) MAY also be included in this array (names starting with `_`).

### <a id="server--client-groupupdate"></a><a id="section-10.21"></a>10.21. Server → Client: `group/update`

此客户端所属的组的状态更新。

在连接上的第一个 `server/activate` 之后以及下面列出的任何字段发生更改时，服务器必须迅速发送此消息。

每条消息必须携带下面列出的所有字段。

- `playback_state`: 'playing' | 'stopped' - playback state of the group. A paused group reports `'stopped'`
- `group_id`: string - identifier of the group this client is part of: 32 bytes chosen by the server, base64url-encoded without padding (43 characters). A value that is not 43 base64url characters is a protocol error: the client MUST close the connection. The identifier MUST NOT change while the group exists, but MAY change after a server restart
- `group_name`: string - friendly name of the group, [plain text](#definitions). MUST be at most 64 bytes in UTF-8

### <a id="server--client-serverunpair"></a><a id="section-10.22"></a>10.22. Server → Client: `server/unpair`

由已配对的服务器发送，以从客户端删除其自己的配对记录。无论当前 `activities` 如何均有效，需遵守[初始消息序列](#communication)和[重新握手限制](#re-handshake)。无有效载荷字段。

服务器也会删除其相应的配对记录。

**Client behavior:**

- 删除匹配的配对记录，发送 [`client/goodbye`](#client--server-clientgoodbye) 原因 `'unpaired'`，并关闭连接。
- 如果会话[未配对](#definitions)，忽略该消息并继续不变。

### <a id="client--server-clientgoodbye"></a><a id="section-10.23"></a>10.23. Client → Server: `client/goodbye`

由客户端在优雅关闭连接之前发送。这允许客户端通知服务器其断开连接的原因。

收到此消息后，服务器应当发起断开连接。

- `reason`: 'another_server' | 'shutdown' | 'restart' | 'user_request' | 'unauthorized' | 'pairing_required' | 'concurrent_attempt' | 'unpaired'
  - `'another_server'` - the client is switching to a different server. A client that leaves one server for another MUST send this reason to the server it is leaving. The server SHOULD NOT auto-reconnect but SHOULD show the client as available for future playback
  - `'shutdown'` - the client is shutting down. When the device is powering off or otherwise going offline and no more specific reason applies, clients SHOULD send this reason. The server SHOULD auto-reconnect
  - `'restart'` - the client is restarting and will reconnect. The server SHOULD auto-reconnect
  - `'user_request'` - operator explicitly requested to disconnect from this server. The server SHOULD NOT auto-reconnect
  - `'unauthorized'` - the server declared an activity set or `active_roles` the client is not authorized for (see [`server/activate`](#server--client-serveractivate)). The server SHOULD NOT auto-reconnect with the same activity set
  - `'pairing_required'` - the client refused, or no longer admits, an [unpaired access](#unpaired-access) connection because it does not have unpaired access enabled. The server SHOULD NOT auto-reconnect without pairing first
  - `'concurrent_attempt'` - the client refused the connection under the [multiple-server admission rules](#multiple-servers-server-initiated). The server MAY retry later
  - `'unpaired'` - the client has processed [`server/unpair`](#server--client-serverunpair) from this server. The server SHOULD NOT auto-reconnect

An auto-reconnect is any new connection made without an operator action, including one prompted by an mDNS response for the client, whether it reports a new service or updates a known one.

While the client's mDNS service is removed, servers SHOULD stop retrying an auto-reconnect and wait for an mDNS response to report the client again.

在客户端发起的连接上，服务器无法重新连接；此时重新连接指导适用于客户端重新建立连接。

连接可能会在没有此消息的情况下丢失（例如，崩溃、网络丢失）。除非本规范要求，否则客户端可以故意在不发送 `client/goodbye` 的情况下关闭。发送 `client/goodbye` 后，客户端可以立即关闭而无需等待服务器断开连接。当客户端在不发送 `client/goodbye` 的情况下断开连接时：

- On a connection whose `activities` are empty, or include `'playback'`, servers SHOULD assume the disconnect reason is `'restart'` and attempt to auto-reconnect.
- Otherwise, servers SHOULD treat the drop as a session termination and not auto-reconnect; resumption, if desired, is operator-driven.
- Servers SHOULD also apply backoff on repeated Noise-handshake failures to avoid tight reconnect loops.

## <a id="pairing"></a><a id="section-11"></a>11. Pairing

Pairing is the one-time setup that mutually authenticates a client and a server. The pairing flow uses the same WebSocket endpoint and [`KKpsk2`](#encryption) Noise pattern as every other connection; only the PSK fed into the handshake and the client's post-handshake routing differ (see [Pre-shared key](#pre-shared-key)). After any successful pairing both sides persist the new pairing record, then the server initiates an in-band [re-handshake](#re-handshake) to the newly delivered `long_term_psk`, promoting the channel to a paired session without closing the WebSocket.

This specification defines three pairing methods. Servers MUST implement all three; clients MUST implement the pairing PSK method and MAY implement additionally other methods.

### <a id="methods"></a><a id="section-11.1"></a>11.1. Methods

1. **Pairing PSK** - pairing authenticated by a [pairing PSK](#definitions); no PAKE round, no pairing code. See [Pairing PSK flow](#pairing-psk-flow).
2. **Dynamic pairing code** - pairing with a per-session [pairing code](#definitions) that the client derives from a commit-and-reveal binding to the Noise handshake and emits via an out-channel (display, speaker, etc.) for the operator to enter into the server. See [Dynamic pairing code flow](#dynamic-pairing-code-flow).
3. **Static pairing code** - pairing with a fixed [pairing code](#definitions). Appropriate for devices with no out-channel; vulnerable to MITM if the pairing code is disclosed. See [Static pairing code flow](#static-pairing-code-flow).

客户端只有在 `server_kc` 验证通过之后才会揭示新的长期 PSK，且仅以[在 CPace 输出下密封](#wrapping)的 `wrapped_psk` 形式揭示：无法完成 PAKE 的对端——配对码错误，或是在两次握手之间进行中继的中间人，其不同的 `h` 使每条链路得到不同的 `sid`——既不会触发揭示，也无法将其解封装。

静态配对方法（配对 PSK、静态配对码）不使用设备的输出通道。动态配对（动态配对码）会占用输出通道——通常是音频输出或显示器——来呈现每会话的配对码。当输出通道同时也是某个角色的输出时，客户端会在尝试期间在本地暂停该输出（参见[进入和退出配对](#entering-and-leaving-pairing)）。

Static pairing methods (pairing PSK, static pairing code) do not use the device's out-channel. Dynamic pairing (dynamic pairing code) takes over the out-channel - typically the audio output or display - to emit the per-session pairing code.

Clients with a usable out-channel (display, speaker, etc.) SHOULD offer `dynamic_pairing_code` rather than `static_pairing_code`, which is intended for devices without one. Clients whose display can render a QR code should also offer the `'qr_code'` [emission format](#dynamic-pairing-code-flow).

### <a id="pairing-records"></a><a id="section-11.2"></a>11.2. Pairing records

服务器将长期 PSK 与客户端的 `client_id` 一起持久化保存。

客户端必须能够存储至少 5 条配对记录；允许更多。当容量已满时完成配对，客户端必须逐出一条现有记录，以便新记录得以持久化——配对绝不会因记录存储空间不足而失败。逐出哪条记录由实现自行决定（例如最久未使用的），但客户端不得（MUST NOT）逐出支撑当前已打开连接（无论是临时连接还是已接纳连接）的记录；客户端必须将其并发打开的已配对连接数量限制在记录容量以下（参见[多服务器](#multiple-servers-server-initiated)），从而确保始终存在可逐出的记录。

逐出不需要任何线路信号。被逐出的服务器在下一次握手时引用的 `psk_id` 已不再被客户端持有，从而落入 [Sentinel 回退](#sentinel-fallback)：服务器会收到一个经过身份验证的凭据不匹配信号，并可以为其操作者提供重新配对。

Eviction needs no wire signal. An evicted server's next handshake references a `psk_id` the client no longer holds and lands in the [Sentinel fallback](#sentinel-fallback): the server receives an authenticated credential-mismatch signal and can offer its operator re-pairing.

### <a id="entering-and-leaving-pairing"></a><a id="section-11.3"></a>11.3. Entering and leaving pairing

Pairing can run alongside playback. A [`server/activate`](#server--client-serveractivate) that adds `'pairing'` to `activities` does not by itself affect `active_roles`, streams, or group membership. Where a [pairing window](#pairing-window) holds server-driven output - the speaker playing the stream, the display showing artwork - the client suspends it locally, staying [`available`](#client--server-clientstate) throughout. Streams stay open and their timeline is unaffected: a player discards the audio scheduled during the hold and afterwards resumes in sync.

Each pairing `server/activate` admits one **pairing attempt**, in progress from [`client/pair-init`](#client--server-clientpair-init) until success or [`pair/abort`](#client--server-pairabort). [`client/pair-pending`](#client--server-clientpair-pending) precedes an attempt and does not start it. The client bounds each attempt with an **attempt timeout** measured from its first message (recommended 2 minutes); on expiry it sends `pair/abort` with reason `'attempt_timeout'`.

同一个 `server/activate` 也可以在不做最终化的情况下结束一次配对尝试：它替代 [`server/pair-finalize`](#server--client-serverpair-finalize) 发送，不持久化任何内容，并丢弃已收到的任何 PSK。在发送 [`client/pair-finalize`](#client--server-clientpair-finalize) 之后收到 `server/activate` 的客户端同样不持久化任何内容。

在发送 `pair/abort` 或退出配对之后，服务器会静默丢弃客户端仍在途中的配对消息——即在客户端察觉中止或退出 `server/activate` 之前发送的消息。已中止尝试的客户端同样会静默丢弃在下一个 `server/activate` 之前收到的配对消息。

服务器可以在配对尝试期间的任意时点发送这种起取消作用的 `server/activate`。客户端收到后会放弃该尝试，丢弃全部配对状态，并按所声明的活动继续运行；被放弃的尝试不占用[配对窗口](#pairing-window)的尝试次数，只有当配对码已经开始呈现时才计入[轮次上限](#rounds)。因操作者操作而取消的服务器应当先发送原因为 `user_cancelled` 的 [`pair/abort`](#client--server-pairabort)，以便客户端能呈现尝试结束的原因。服务器在等待 [`client/pair-init`](#client--server-clientpair-init) 期间应当应用自己的超时，到期时按上述方式取消。

A server MAY send such a cancelling `server/activate` at any point during a pairing attempt. On receipt the client abandons the attempt, discarding all pairing state, and proceeds under the declared activities; an abandoned attempt does not count against a [pairing window](#pairing-window), and its rounds count toward the [round limit](#rounds) only when the code was already being emitted. A server cancelling on operator action SHOULD first send [`pair/abort`](#client--server-pairabort) with reason `'user_cancelled'`, so the client can surface why the attempt ended. Servers SHOULD apply their own timeout while waiting for [`client/pair-init`](#client--server-clientpair-init), cancelling as above on expiry.

### <a id="unpaired-access"></a><a id="section-11.4"></a>11.4. Unpaired access

当未配对访问被启用时，客户端可以发送原因为 `'restart'` 的 [`client/goodbye`](#client--server-clientgoodbye)，关闭现有的未配对连接，以便下一次 `client/hello` 通告更新后的设置。

在服务器侧，未配对访问受**操作者批准**的约束，批准按 [`client_id`](#definitions) 逐一授予：服务器不得在与其操作者尚未批准的客户端的[未配对](#definitions)连接上声明 `'playback'` 或激活角色。操作者通过专用的批准控件授予批准。服务器也可以将明确表示要使用该客户端的操作者动作（例如在其上开始播放）视为默示批准。批准应当持久保存，必须可由操作者撤销，并且必须在配对成功后丢弃。服务器侧没有对应的线路标志：它只需在 [`server/activate`](#server--client-serveractivate) 中激活角色或声明 `'playback'` 即可授予未配对访问。服务器可以将连接保持在 `activities` 为空的状态，随时准备在获得批准后激活角色，或进入配对。

当客户端尚未获得批准时，服务器应当识别它并将其呈现给操作者。在呈现客户端时，服务器必须清晰区分既未配对也未获批的客户端与已配对或已获批的客户端，以免声称使用熟悉名称的新客户端冒充现有设备。当未获批的客户端提供配对时，服务器必须将配对作为该客户端明确可用的操作呈现出来。对于已获批的客户端，配对应当保持可用，作为一种升级选项。

While a client is unapproved, the server SHOULD identify and present it to the operator, including a client that rejected the server's connection under the [multiple-server rules](#multiple-servers-server-initiated). When presenting clients, a server MUST clearly distinguish those that are neither paired nor approved from those that are, so a new client claiming a familiar name cannot pass for an existing device. When an unapproved client offers pairing, the server MUST present it as a clearly available action for that client. For an approved client, pairing SHOULD stay available as an upgrade.

**Security:** Unpaired connections are vulnerable to **man-in-the-middle attacks**. The Sentinel PSK is a published constant, and in the unpaired case neither peer's static key is bound to its identity by any authenticated out-of-band exchange; an attacker on the local network may therefore impersonate either side. The Noise handshake still provides confidentiality and replay protection for the session itself, but offers no assurance about which peer it was established with.

### <a id="pairing-psk-flow"></a><a id="section-11.5"></a>11.5. Pairing PSK flow

The Noise handshake completes using the pairing PSK, authenticating both sides. After the pairing `server/activate`, the client MUST send [`client/pair-init`](#client--server-clientpair-init) followed immediately by [`client/pair-finalize`](#client--server-clientpair-finalize), without waiting for a server response.

**Lifecycle:** The client's pairing PSK MUST be drawn from a [CSPRNG](#definitions) per device and MUST NOT be a fixed default shared across devices, whether provisioned at manufacture or generated by the client. It persists across reboots and is per-client and long-lived: a successful pairing does not consume it (pairing produces a separate [long-term PSK](#definitions)), so it can pair the client with any number of servers. The [pairing token](#pairing-token) is therefore a credential: anyone holding it can pair any server with the client at any time.

```mermaid
sequenceDiagram
    participant Client
    participant Server

    Note over Client,Server: Initial Noise handshake completes with the pairing PSK

    Server->>Client: server/hello (name)
    Client->>Server: client/hello (supported_pair_methods)
    Server->>Client: server/activate (activities=['pairing'], active_roles=[], pairing={method: 'pairing_psk'})
    Client->>Server: client/pair-init
    Client->>Server: client/pair-finalize (long_term_psk)
    Server->>Client: server/pair-finalize
    Note over Client,Server: Both sides persist the pairing record. Server re-handshakes to the new long-term PSK, then sends server/activate.
```

If a connection is already open under any other PSK - Sentinel or a [long-term PSK](#definitions) - when the operator picks `'pairing_psk'`, the server first [re-handshakes](#re-handshake) to the pairing PSK before sending the `server/activate` shown above.

由此流程产生两项客户端的常设义务：

1. The client MUST keep its pairing PSK among its handshake PSK candidates at all times, not only while a pairing activity is running: the server's re-handshake to the pairing PSK succeeds only if the client already recognizes its `psk_id`.
2. Before sending [`client/pair-init`](#client--server-clientpair-init), the client MUST verify that the connection's matched PSK is the pairing PSK (the receiving side of the `pairing.method` invariant in [`server/activate`](#server--client-serveractivate)); on mismatch it aborts with [`pair/abort`](#client--server-pairabort) reason `'method_not_supported'`.

**Pairing token:** A server needs both the [pairing PSK](#definitions) and the client's static public key to select and verify the client's Noise identity. The two are distributed together in a version-0 [pairing token](#pairing-token):

```
payload = client_key (32 bytes) || pairing_psk (32 bytes)
```

- `client_key` - 原始的 32 字节 Curve25519 公钥，其 base64url 形式即 [`client_id`](#identities)。
- `pairing_psk` - 原始的 32 字节[配对 PSK](#definitions)。

操作者将该令牌输入服务器以开始此流程。配对 PSK 必须以令牌的形式暴露，而非裸 PSK。在配对之前，服务器必须确认解码得到的 `client_key` 与连接上出示的 `client_id` 一致。

`client_key = 0x00 0x01 … 0x1f` 与 `pairing_psk = 0xe0 0xe1 … 0xff` 的参考向量：

```
SP:0AAAQEAYEAUDAOCAJBIFQYDIOB4IBCEQTCQKRMFYYDENBWHA5DYP6BYPC4PSOLZXH5DU6V97M5XXO74HR6LZ7J5PW674PT6X37T6757Y
```

### <a id="dynamic-pairing-code-flow"></a><a id="section-11.6"></a>11.6. Dynamic pairing code flow

Pairing with a per-session pairing code derived from the Noise handshake and emitted by the client via its out-channel, in one of two **emission formats** (the activation's [`format`](#server--client-serveractivate)): `'digits'` - a decimal code the operator types into the server - or `'qr_code'` - a code rendered as a QR code that the operator scans into the server. Either way, a [PAKE](#pake) round authenticates both sides. Every attempt is gesture-gated by a [pairing window](#pairing-window).

```mermaid
sequenceDiagram
    participant Client
    participant Server

    Note over Client,Server: Initial Noise handshake completes with the Sentinel PSK

    Server->>Client: server/hello (name)
    Client->>Server: client/hello (supported_pair_methods)
    Note over Server: Operator picks dynamic pairing code
    Server->>Client: server/activate (activities=['pairing'], active_roles=[], pairing={method: 'dynamic_pairing_code', format: 'digits'|'qr_code'})
    opt no window open
        Client->>Server: client/pair-pending
        Note over Client: Operator opens pairing window
    end
    Client->>Server: client/pair-init (commit_B)
    loop until server_kc verifies
        Server->>Client: server/pair-init (nonce_A only in the first round)
        Note over Client: Derive pairing code from (h, nonce_A, nonce_B) in the first round, emit via out-channel
        Note over Server: Operator enters pairing code
        Server->>Client: server/pair-auth (pake_msg_1)
        Client->>Server: client/pair-auth (pake_msg_2)
        Server->>Client: server/pair-confirm (server_kc)
        Note over Client: Verify server_kc
        opt server_kc fails
            Client->>Server: client/pair-retry
        end
    end
    Client->>Server: client/pair-confirm (client_kc, wrapped_nonce_B)
    Note over Server: Verify client_kc, commit opening, and pairing code binding
    Note over Client: Sent back-to-back, no server response awaited
    Client->>Server: client/pair-finalize (wrapped_psk)
    Server->>Client: server/pair-finalize
    Note over Client,Server: Both sides persist the pairing record. Server re-handshakes to the new long-term PSK, then sends server/activate.
```

**Binding values:** The dynamic pairing code flow introduces three values across two messages that bind the pairing code to the underlying Noise handshake:

- `nonce_A` - 32 bytes drawn from a [CSPRNG](#definitions) by the server, sent in the first round's [`server/pair-init`](#server--client-serverpair-init), base64url-encoded (43 characters).
- `nonce_B` - 32 bytes drawn from a [CSPRNG](#definitions) by the client, kept private until [`client/pair-confirm`](#client--server-clientpair-confirm) reveals it as `wrapped_nonce_B`, [sealed under the CPace output](#wrapping).
- `commit_B` - `SHA-256("sendspin-pair-commit-v1" || nonce_B)`, sent by the client in [`client/pair-init`](#client--server-clientpair-init) before any value from the server is known (32 bytes base64url-encoded, 43 characters). Locks the client's contribution to the pairing code derivation.

**Pairing code derivation:** Both formats derive the pairing code from the same digest of the Noise handshake hash `h` and the two nonces:

```
digest   = SHA-256("sendspin-pairing-code-derive-v1" || h || nonce_A || nonce_B)

digits:   code_int = uint256_be(digest) mod 10^6
          code     = decimal(code_int) zero-padded to 6 digits
qr_code:  code     = digest[0..23]
```

The hash input is the UTF-8 bytes of the literal label `"sendspin-pairing-code-derive-v1"` (no separator, no NUL terminator) followed by `h` (32 bytes, raw), `nonce_A` (32 bytes, raw), and `nonce_B` (32 bytes, raw). In the `'digits'` format the full 32-byte SHA-256 output is interpreted as an unsigned big-endian 256-bit integer and reduced modulo 10^6, zero-padded on the left to exactly 6 ASCII digits. The pairing code bytes fed into CPace as `PRS` are these 6 ASCII digits - the same per-digit encoding as the static pairing code. In the `'qr_code'` format the pairing code is binary - the first 24 bytes of the digest - and the code bytes fed into CPace as `PRS` are these 24 raw bytes.

**Digits emission:** A client that displays the pairing code follows [Pairing code presentation](#pairing-code-presentation). A client that speaks it does so from audio it bundles itself - recordings or a synthesizer - and the server supplies none. A speaking client SHOULD use the best-matching language it supports, treating the server's [`languages`](#server--client-serverhello) as the language priority list under [RFC 4647](https://www.rfc-editor.org/rfc/rfc4647#section-3.4) Lookup matching, and falling back to its own default when nothing matches. Spoken emission reads single digits in the [presentation groups](#pairing-code-presentation) and SHOULD leave a short gap between digits and a longer one between groups.

**QR-code emission:** In the `'qr_code'` format the client presents the pairing code as a version-1 [pairing token](#pairing-token) with the 24-byte code as its payload (39 body characters), rendered as a QR code on its display. The server applies the token [decoding](#pairing-token) rules to operator input; the first 24 payload bytes are the entered pairing code.

`code = 0xe0 0xe1 … 0xf7` 的参考向量：

```
SP:14DQ6FY7E4XTOP9HJ5LV6Z3PO57YPD4XT6T97N5Y
```

**Forged emission:** The code authenticates the client only if the operator obtains it from the client's own pairing logic. Any server the client admits - [unpaired](#unpaired-access) or paired - can drive the same display or speaker through a role, so an attacker between the two can run the pairing itself and have the client show or speak the attacker's code as artwork or audio; the operator enters it, and the server pairs with the attacker. The client MUST therefore emit the code only during an attempt that a [pairing window](#pairing-window) gates, which holds its out-channels. The server cannot tell whether the client it talks to is the device the operator looks at, so for every dynamic attempt it MUST instruct the operator to trigger pairing on the device before reading the code, and that a code the device shows without that is not to be trusted.

**Client verification:** On receipt of [`server/pair-confirm`](#server--client-serverpair-confirm), the client verifies the CPace MCF tag `server_kc`. On failure the client answers with [`client/pair-retry`](#client--server-clientpair-retry) or [`pair/abort`](#client--server-pairabort); see [Rounds](#rounds). The binding values, and so the pairing code, are unchanged across rounds: a client that displays it keeps showing it, and a client that speaks it speaks it again in each round.

**Server verification:** When [`client/pair-confirm`](#client--server-clientpair-confirm) arrives, the server verifies, in this order:

1. CPace MCF 标签 `client_kc`
2. `wrapped_nonce_B` [解封装](#wrapping)出的 `nonce_B` 满足 `SHA-256("sendspin-pair-commit-v1" || nonce_B) == commit_B`
3. `derived_code(h, nonce_A, nonce_B) == code_entered`

A failed key confirmation results in [`pair/abort`](#client--server-pairabort) with reason `'pairing_code_mismatch'`. A `wrapped_nonce_B` that fails to decrypt, a recovered `nonce_B` that does not match `commit_B`, or an entered code that fails the binding check is a [protocol error](#protocol-errors). Any failure discards the received `wrapped_psk`. Only when all three checks pass does the server process [`client/pair-finalize`](#client--server-clientpair-finalize), [unwrapping](#wrapping) the PSK.

#### <a id="rounds"></a><a id="section-11.6.1"></a>11.6.1. Rounds

An attempt runs **rounds** against the same pairing code. A round begins with [`server/pair-init`](#server--client-serverpair-init) and ends with the client's verification of `server_kc` from [`server/pair-confirm`](#server--client-serverpair-confirm), or with the attempt. Within it the client emits the code, the operator enters it, and a separate CPace run - fresh scalars, its own `sid` - follows. On a verified `server_kc` the client continues with [`client/pair-confirm`](#client--server-clientpair-confirm). On failure the client either sends [`client/pair-retry`](#client--server-clientpair-retry), asking for another round, or ends the attempt with [`pair/abort`](#client--server-pairabort) reason `'pairing_code_mismatch'`. The client SHOULD retry, and MUST abort instead at the round limit. A retry keeps the attempt, its pairing code, and its running [attempt timeout](#entering-and-leaving-pairing) in place; the server begins the next round with a new `server/pair-init`.

After 20 failed rounds within a [pairing window](#pairing-window) - the **round limit** - the client MUST abort rather than retry; the window is [exhausted](#pairing-window) and further attempts wait for a new one. A client MAY apply a lower limit, and MAY likewise abort rather than retry short of it.

该上限并不是错误状态——该方法仍然保持可用——在它暂缓尝试期间，客户端发送 [`client/pair-pending`](#client--server-clientpair-pending)，并可在 `message` 中可选地说明它在等待什么。

The server MUST NOT send [`server/pair-auth`](#server--client-serverpair-auth) in a round until the operator has entered the pairing code in that round. After 20 rounds in an attempt the server MUST NOT begin another, and answers [`client/pair-retry`](#client--server-clientpair-retry) with [`pair/abort`](#client--server-pairabort) reason `'pairing_code_mismatch'`.

### <a id="static-pairing-code-flow"></a><a id="section-11.7"></a>11.7. Static pairing code flow

使用固定的配对码进行配对。操作者将其输入服务器，由一个 [PAKE](#pake) 轮次对双方进行身份验证。每次尝试都受[配对窗口](#pairing-window)的手势约束。

**Lifecycle:** The static pairing code is a fixed 8-digit value. A factory-provisioned pairing code MUST be drawn uniformly at random from a [CSPRNG](#definitions) per device and MUST NOT be a fixed default shared across devices; a shared default would let anyone pair with any such device.

```mermaid
sequenceDiagram
    participant Client
    participant Server

    Note over Client,Server: Initial Noise handshake completes with the Sentinel PSK

    Server->>Client: server/hello (name)
    Client->>Server: client/hello (supported_pair_methods)
    Note over Server: Operator picks static pairing code
    Server->>Client: server/activate (activities=['pairing'], active_roles=[], pairing={method: 'static_pairing_code'})
    opt no window open
        Client->>Server: client/pair-pending
        Note over Client: Operator opens pairing window
    end
    Client->>Server: client/pair-init
    Note over Server: Operator enters static pairing code
    Server->>Client: server/pair-auth (pake_msg_1)
    Client->>Server: client/pair-auth (pake_msg_2)
    Server->>Client: server/pair-confirm (server_kc)
    Note over Client: Verify server_kc
    Client->>Server: client/pair-confirm (client_kc)
    Note over Server: Verify client_kc
    Note over Client: Sent back-to-back, no server response awaited
    Client->>Server: client/pair-finalize (wrapped_psk)
    Server->>Client: server/pair-finalize
    Note over Client,Server: Both sides persist the pairing record. Server re-handshakes to the new long-term PSK, then sends server/activate.
```

**Client verification:** On receipt of [`server/pair-confirm`](#server--client-serverpair-confirm), the client verifies the CPace MCF tag `server_kc`. On failure the client sends [`pair/abort`](#client--server-pairabort) with reason `'pairing_code_mismatch'`.

**Server verification:** When [`client/pair-confirm`](#client--server-clientpair-confirm) arrives, the server verifies the CPace MCF tag `client_kc` before processing [`client/pair-finalize`](#client--server-clientpair-finalize). On failure the server sends [`pair/abort`](#client--server-pairabort) with reason `'pairing_code_mismatch'` and discards the received `wrapped_psk`. On success it processes `client/pair-finalize`, [unwrapping](#wrapping) the PSK.

### <a id="pairing-window"></a><a id="section-11.8"></a>11.8. Pairing window

A **pairing window** is a state in which the client has decided to accept pairing attempts. The window admits attempts only on the connection that carries its first, and closes on a completed pairing, cancellation by an operator gesture on the client, window-lifetime expiry, or a new opening gesture. It is exhausted after its fifth failed attempt (the client's verification of `server_kc` fails) in the static pairing code flow or at the [round limit](#rounds) in the dynamic pairing code flow: it stays open but admits no further attempts. Drop of its connection frees an unexhausted window for another connection's first attempt. An attempt that ends any other way - timed out or cancelled - neither closes nor exhausts the window.

An attempt is **gesture-gated** - the client withholds [`client/pair-init`](#client--server-clientpair-init) until a window is open - for every `'static_pairing_code'` and `'dynamic_pairing_code'` attempt.

**Pairing window mechanics:**

- **Opening the window:** An operator gesture on the client - a physical button press, a reset-pinhole press, a button combo, a specific power-cycle pattern, a shake or motion gesture, an action taken through a surface no server can drive, or any equivalent implementation-defined action. Gestures SHOULD be deliberate and hard to induce remotely.
- **Window lifetime:** From window opening, without pausing during attempts. Recommended 5 minutes. On expiry, the window closes silently. An attempt already in progress runs to its own end, but starting another requires a new pairing window.
- **Signal to the server:** The client sends [`client/pair-init`](#client--server-clientpair-init) once the window is open and the [`server/activate`](#server--client-serveractivate) has arrived; while a gesture is awaited it signals [`client/pair-pending`](#client--server-clientpair-pending), optionally naming the gesture in `message`. The server MUST NOT send [`server/pair-auth`](#server--client-serverpair-auth) or [`server/pair-init`](#server--client-serverpair-init) until it has received `client/pair-init`.
- **Out-channel hold:** A client that offers `dynamic_pairing_code` MUST suspend all server-driven output, not only on the emitting out-channel, while a window is open or an attempt it gates is in progress, emitting nothing but pairing state: the code during a dynamic attempt, otherwise its pairing state, such as that it is waiting (see [Forged emission](#dynamic-pairing-code-flow)).

### <a id="pairing-code-presentation"></a><a id="section-11.9"></a>11.9. Pairing code presentation

Grouping is presentation-only: the pairing code value is the contiguous digits, and separators never enter derivation, entry, or `PRS`. The 6-digit dynamic pairing code SHOULD be presented grouped `3-3`, the 8-digit static pairing code `4-4`, with a hyphen between groups (`123-456`, `1234-5678`). Servers SHOULD present matching grouped entry that makes the expected length evident (e.g., one slot per digit) and SHOULD strip separator characters (spaces, hyphens) from typed input.

### <a id="pairing-token"></a><a id="section-11.10"></a>11.10. Pairing token

**配对令牌**是一个单一的不区分大小写的 ASCII 字符串，承载配对密钥，由操作者通过带外方式（复制/粘贴、二维码扫描）从客户端转移到服务器。令牌由固定的 `SP:` 前缀、一个版本号和一个 base32 编码的主体组成：

```
token = "SP:" || version || body
```

- `version` - a single alphanumeric character selecting the payload the body carries. This document defines version `0` - a [pairing PSK with the client identity](#pairing-psk-flow) - and version `1` - a per-session [dynamic pairing code](#dynamic-pairing-code-flow) in the `'qr_code'` emission format.

载荷通过以下步骤变为 `body`：

1. base32-encoding it per [RFC 4648](https://www.rfc-editor.org/rfc/rfc4648#section-6) (alphabet `A-Z`, `2-7`),
2. stripping the `=` padding, then
3. transliterating every `2` to `9`.

Tokens are drawn only from the QR code alphanumeric set (`0-9`, `A-Z`, `:`), so they render as compact QR codes and survive manual transcription. A QR code carries the token string verbatim, with no URI scheme or wrapper, so a scan and a copy/paste yield identical input.

解码是上述变换的逆过程，并且必须对操作者提供的输入保持宽容：

1. 去除首尾空白并将其转为大写。
2. 如果存在，去掉开头的 `SP:`。第一个字符是 `version`；拒绝无法识别的版本。期望特定版本的接口会拒绝其他版本。
3. 将每个 `9` 转写回 `2`，用 `=` 重新填充至 8 的倍数个字符，再进行 base32 解码得到载荷。

解码器必须拒绝格式错误的输入，包括载荷长度短于其版本所定义长度的情况。超出该版本所定义范围的载荷字节保留供未来扩展使用：解码器必须忽略它们。

### <a id="pake"></a><a id="section-11.11"></a>11.11. PAKE

基于配对码的配对流程使用 **CPACE-X25519-SHA512** 作为 PAKE 构造，定义于 [draft-irtf-cfrg-cpace-21](https://datatracker.ietf.org/doc/draft-irtf-cfrg-cpace/21/)。该协议以发起方-响应方模式运行，并采用显式的相互确认流程（Mutual Confirmation Flow，MCF）。服务器扮演 `A` 角色（发起方）；客户端扮演 `B` 角色（响应方）。

Sendspin 按如下方式实例化 CPace 的各项输入：

- `PRS` - the pairing code as a byte string: the literal decimal digits as UTF-8 (e.g., `0x31 0x32 0x33 0x34 0x35 0x36 0x37 0x38` for the pairing code `"12345678"`), or in the `'qr_code'` emission format the raw 24-byte code.
- `sid` - the UTF-8 bytes `"sendspin-pair-pake-v1"` || `h` || `pairing_index` || `round`. `h` is the Noise handshake hash (32 bytes, raw) available immediately after Noise transport mode begins; `pairing_index` is the number of pairing [`server/activate`](#server--client-serveractivate) messages sent since the last Noise handshake, encoded as a big-endian uint32 (4 bytes); `round` is the number of the [round](#rounds) within the attempt, 1 for the first - always 1 in the static pairing code flow - encoded as a big-endian uint32 (4 bytes).
- `CI` - empty.
- `ADa` - the UTF-8 bytes `"server"`.
- `ADb` - the UTF-8 bytes `"client"`.

四个配对消息字段承载相应的 CPace 值，base64url 编码且无填充：

| Sendspin 字段 | 承载于 | CPace 值 | 字节数 | base64url 长度 |
|---|---|---|---|---|
| `pake_msg_1` | [`server/pair-auth`](#server--client-serverpair-auth) | `Ya`（服务器的公开份额） | 32 | 43 |
| `pake_msg_2` | [`client/pair-auth`](#client--server-clientpair-auth) | `Yb`（客户端的公开份额） | 32 | 43 |
| `server_kc` | [`server/pair-confirm`](#server--client-serverpair-confirm) | `Ta`（服务器的 MCF 标签，HMAC-SHA-512） | 64 | 86 |
| `client_kc` | [`client/pair-confirm`](#client--server-clientpair-confirm) | `Tb`（客户端的 MCF 标签，HMAC-SHA-512） | 64 | 86 |

### <a id="wrapping"></a><a id="section-11.12"></a>11.12. Wrapping

In the code-based flows, two values cross the wire only sealed under the CPace output: the new long-term PSK, carried as `wrapped_psk` in [`client/pair-finalize`](#client--server-clientpair-finalize), and - in the dynamic pairing code flow - the commitment opening `nonce_B`, carried as `wrapped_nonce_B` in [`client/pair-confirm`](#client--server-clientpair-confirm). Both sides derive a key per field:

```
K_wrap = SHA-256(label || sid || ISK)
```

with `label` `"sendspin-pair-psk-wrap-v1"` for `wrapped_psk` and `"sendspin-pair-nonce-wrap-v1"` for `wrapped_nonce_B`. The hash input is the UTF-8 bytes of the literal label (no separator, no NUL terminator) followed by `sid` (the CPace session id defined in [PAKE](#pake), raw) and `ISK` (the 64-byte CPace intermediate session key, raw). To wrap, the client encrypts the 32-byte value with the AEAD of the connection's negotiated [cipher suite](#cipher-suites), key `K_wrap`, a 12-byte all-zero nonce, and empty associated data; the field carries the 48-byte ciphertext-plus-tag, base64url-encoded without padding (64 characters). To unwrap, the server decrypts with the same AEAD, key, and nonce, recovering the 32-byte value.

### <a id="protocol-errors"></a><a id="section-11.13"></a>11.13. Protocol errors

A condition during pairing that no conformant peer produces - a malformed or missing field, a CPace share with the wrong length or encoding a low-order point, a revealed nonce that does not match its commitment, an entered code that fails the binding check, a `wrapped_nonce_B` or `wrapped_psk` that fails to decrypt, a delivered long-term PSK equal to the Sentinel PSK or to the pairing PSK the connection is keyed by - is a **protocol error**: the detecting side closes the WebSocket without sending any application-level error message, and persists nothing.

### <a id="client--server-clienthello-pair-method-descriptor"></a><a id="section-11.14"></a>11.14. Client → Server: `client/hello` pair-method descriptor

[`client/hello`](#client--server-clienthello) 中的 `supported_pair_methods` 是一个以配对方法标识符为键的对象。每个值都是一个描述符对象，用于通告客户端所期望的操作者交互类型，以便服务器呈现相应的 UX。

- `pairing_psk`: 对象
  - `locations?`: ('device' | 'leaflet' | 'operator')[]
- `static_pairing_code?`: 对象
  - `locations?`: ('device' | 'leaflet' | 'operator')[]
- `dynamic_pairing_code?`: object
  - `out_channels`: ('display' | 'speaker')[] - the channels through which the per-session pairing code is conveyed to the operator
  - `formats`: ('digits' | 'qr_code')[] - the [emission formats](#dynamic-pairing-code-flow) the client offers. Non-empty; `'qr_code'` requires a display able to render a QR code

`locations` 是一个信息性提示，列出操作者可以在何处找到该方法所配置的密钥：印刷在设备上、印在包装盒内的说明单上，或由操作者设置。印刷的配对 PSK 必须以其[配对令牌](#pairing-token)的二维码形式呈现。

服务器必须忽略其无法识别的键——不验证其值——并只在其余键中选择。它同样必须忽略无法识别的 `formats`、`out_channels` 和 `locations` 值；如果某个 `dynamic_pairing_code` 处理后没有任何可识别的格式或可识别的通道，则将其视为无法识别的键。此处未定义的标识符保留用于本规范的未来修订版。与[未实现的角色](#detecting-outdated-servers)一样，服务器应当跟踪被忽略的标识符：它们表明客户端所使用的规范修订版比服务器更新。

### <a id="messages"></a><a id="section-11.15"></a>11.15. Messages

The pairing messages below are listed in the order they appear in the dynamic pairing code flow (the most complete sequence). The static pairing code flow omits the [`server/pair-init`](#server--client-serverpair-init) and [`client/pair-retry`](#client--server-clientpair-retry) messages and the `commit_B` / `wrapped_nonce_B` fields; the pairing PSK flow additionally omits all `pair-pending`, `pair-auth`, and `pair-confirm` messages.

**Sequence violations:** A pairing message that is out of sequence for the selected method and current state - and not covered by the silent-discard rules in [Entering and leaving pairing](#entering-and-leaving-pairing) - is a [protocol error](#protocol-errors).

**Pairing index:** [`client/pair-pending`](#client--server-clientpair-pending) and [`client/pair-init`](#client--server-clientpair-init) carry a `pairing_index` - the number of pairing [`server/activate`](#server--client-serveractivate) messages received since the last Noise handshake. A value lower than the server's own count is a leftover from a superseded pairing and is discarded silently; a higher value is a [protocol error](#protocol-errors).

#### <a id="client--server-clientpair-pending"></a><a id="section-11.15.1"></a>11.15.1. Client → Server: `client/pair-pending`

Reports that the client is holding back the selected attempt: no [pairing window](#pairing-window) is open, or the open one is exhausted. Sent immediately on receiving such a pairing [`server/activate`](#server--client-serveractivate); [`client/pair-init`](#client--server-clientpair-init) follows once the client is ready. Does not start the [attempt](#entering-and-leaving-pairing) or its timeout. The server SHOULD surface the pending state and any `message` to the operator and apply its own timeout (see [Entering and leaving pairing](#entering-and-leaving-pairing)).

- `pairing_index`: integer - see [Pairing index](#messages)
- `message?`: string - a short [plain text](#definitions) sentence for the operator, such as what to do to proceed, preferably in one of the server's [`languages`](#server--client-serverhello). MUST be at most 200 bytes in UTF-8. It comes from an unauthenticated peer: the server shows it attributed to the device

#### <a id="client--server-clientpair-init"></a><a id="section-11.15.2"></a>11.15.2. Client → Server: `client/pair-init`

启动配对[尝试](#entering-and-leaving-pairing)。在配对 [`server/activate`](#server--client-serveractivate) 已到达且客户端没有[暂缓尝试](#client--server-clientpair-pending)时发送。服务器在收到此消息之前不得发送 [`server/pair-auth`](#server--client-serverpair-auth)（静态配对码）或 [`server/pair-init`](#server--client-serverpair-init)（动态配对码）。

- `pairing_index`: integer - see [Pairing index](#messages); only a match starts the attempt
- `commit_B?`: string - `SHA-256("sendspin-pair-commit-v1" || nonce_B)` (32 bytes base64url-encoded, 43 characters), required in the [dynamic pairing code flow](#dynamic-pairing-code-flow), absent otherwise

#### <a id="server--client-serverpair-init"></a><a id="section-11.15.3"></a>11.15.3. Server → Client: `server/pair-init`

Begins a [round](#rounds) in the [dynamic pairing code flow](#dynamic-pairing-code-flow). In the first round it answers [`client/pair-init`](#client--server-clientpair-init) and carries the server's nonce; after [`client/pair-retry`](#client--server-clientpair-retry) it is sent without one.

- `nonce_A?`: string - 32 bytes drawn from a [CSPRNG](#definitions), base64url-encoded (43 characters), required in the first round, absent otherwise. See [Dynamic pairing code flow](#dynamic-pairing-code-flow)

客户端在第一轮的消息上推导配对码。之后每次收到该消息时都会呈现该码；然后操作者将其键入或扫描进服务器。

#### <a id="server--client-serverpair-auth"></a><a id="section-11.15.4"></a>11.15.4. Server → Client: `server/pair-auth`

Server's CPace public share. Sent once the server has both received [`client/pair-init`](#client--server-clientpair-init) and obtained the pairing code from the operator. In the static pairing code flow the pairing code is available to the operator from the start; in the dynamic pairing code flow the client emits it after [`server/pair-init`](#server--client-serverpair-init).

- `pake_msg_1`: string - server's CPace public share `Ya` (32 bytes base64url-encoded, 43 characters). See [PAKE](#pake)

#### <a id="client--server-clientpair-auth"></a><a id="section-11.15.5"></a>11.15.5. Client → Server: `client/pair-auth`

客户端的 CPace 公开份额，作为对 [`server/pair-auth`](#server--client-serverpair-auth) 的响应发送。

- `pake_msg_2`: string - client's CPace public share `Yb` (32 bytes base64url-encoded, 43 characters). See [PAKE](#pake)

#### <a id="server--client-serverpair-confirm"></a><a id="section-11.15.6"></a>11.15.6. Server → Client: `server/pair-confirm`

服务器的 MCF 标签，在服务器从 `Yb` 推导出其 CPace 会话密钥之后发送。

- `server_kc`: string - server's MCF tag `Ta` (64 bytes base64url-encoded, 86 characters). See [PAKE](#pake)

On receipt, the client verifies `server_kc` before sending [`client/pair-confirm`](#client--server-clientpair-confirm); see [Dynamic pairing code flow](#dynamic-pairing-code-flow) / [Static pairing code flow](#static-pairing-code-flow).

#### <a id="client--server-clientpair-retry"></a><a id="section-11.15.7"></a>11.15.7. Client → Server: `client/pair-retry`

Asks for another [round](#rounds) of a [dynamic pairing code flow](#dynamic-pairing-code-flow) attempt. Sent in place of [`client/pair-confirm`](#client--server-clientpair-confirm) when `server_kc` fails to verify and the client admits another round.

No payload fields.

#### <a id="client--server-clientpair-confirm"></a><a id="section-11.15.8"></a>11.15.8. Client → Server: `client/pair-confirm`

Client's MCF tag, plus (in the dynamic pairing code flow) the sealed opening of the earlier commitment. In code-based pairing, the client sends [`client/pair-finalize`](#client--server-clientpair-finalize) immediately after this message without waiting for a server response.

- `client_kc`: string - client's MCF tag `Tb` (64 bytes base64url-encoded, 86 characters). See [PAKE](#pake)
- `wrapped_nonce_B?`: string - 48-byte [wrapping](#wrapping) of the preimage of `commit_B` sent earlier in [`client/pair-init`](#client--server-clientpair-init), base64url-encoded (64 characters), required in the [dynamic pairing code flow](#dynamic-pairing-code-flow), absent otherwise

On receipt, the server verifies before processing [`client/pair-finalize`](#client--server-clientpair-finalize); see [Dynamic pairing code flow](#dynamic-pairing-code-flow) / [Static pairing code flow](#static-pairing-code-flow).

#### <a id="client--server-clientpair-finalize"></a><a id="section-11.15.9"></a>11.15.9. Client → Server: `client/pair-finalize`

Delivers the long-term PSK established by this pairing. In flows that include a PAKE round, this message is sent immediately after [`client/pair-confirm`](#client--server-clientpair-confirm) without waiting for a server response, and carries the PSK [wrapped](#wrapping) under the CPace output. In the [pairing PSK flow](#pairing-psk-flow), it is sent immediately after [`client/pair-init`](#client--server-clientpair-init) without waiting for a server response, carrying the PSK directly. Exactly one of the two fields is present.

- `long_term_psk?`: string - 43-character base64url-encoded 32-byte [long-term PSK](#definitions) (no padding), required in the [pairing PSK flow](#pairing-psk-flow), absent otherwise
- `wrapped_psk?`: string - 64-character base64url-encoded 48-byte [wrapping](#wrapping) of the new [long-term PSK](#definitions) (no padding), required in the code-based flows, absent otherwise

#### <a id="server--client-serverpair-finalize"></a><a id="section-11.15.10"></a>11.15.10. Server → Client: `server/pair-finalize`

确认服务器已持久化配对记录。客户端在收到此消息后持久化自己的记录。

No payload fields.

#### <a id="client--server-pairabort"></a><a id="section-11.15.11"></a>11.15.11. Client ↔ Server: `pair/abort`

Aborts a pairing attempt, started or not. With reason `'concurrent_attempt'` the sender closes the connection after sending, otherwise the connection stays open. A `pair/abort` received after the receiver has itself ended the attempt has no effect.

- `reason`: string - one of:
  - `'attempt_timeout'` (client) - the pairing attempt did not complete within the [attempt timeout](#entering-and-leaving-pairing)
  - `'concurrent_attempt'` (client) - another pairing attempt is already in progress with this client, or the client rejected or displaced this pairing (see [Multiple servers](#multiple-servers-server-initiated))
  - `'method_not_supported'` (client) - the server's activity set and `pairing.method` are not a permitted combination for the matched PSK, or `pairing.method` names a method the client does not currently offer, or `pairing.format` names an emission format the client does not currently offer
  - `'pairing_code_mismatch'` (client or server) - PAKE key-confirmation failed
  - `'user_cancelled'` (client or server) - operator aborted the pairing through a local UI

## <a id="player-messages"></a><a id="section-12"></a>12. Player messages
This section describes messages specific to clients with the `player` role, which handle audio output and synchronized playback. Player clients receive timestamped audio data, manage their own volume and mute state, and can change their preferred audio format based on their capabilities and current conditions.

`volume` 与 `muted` 相互独立：音量变更（通过 [`server/command`](#server--client-servercommand) 或组音量命令进行）不得（MUST NOT）清除静音状态。

### 客户端 → 服务器：`client/hello` player@v1 支持对象

### <a id="client--server-clienthello-playerv1-support-object"></a><a id="section-12.1"></a>12.1. Client → Server: `client/hello` player@v1 support object

- `player@v1_support`：对象
  - `supported_formats`：对象[] - 按优先顺序排列的受支持音频格式非空列表（第一项为首选）
    - `codec`：'opus' | 'flac' | 'pcm' - 编解码器标识符
    - `channels`：整数 - 支持的声道数（例如 1 = 单声道，2 = 立体声）
    - `sample_rate`：整数 - 采样率，单位为 Hz（例如 44100）
    - `bit_depth`：整数 - 此格式的位深（例如 16、24）；仅对 `pcm` 和 `flac` 有意义，`opus` 则忽略
  - `buffer_capacity`：整数 - 未处理音频块的最大总大小（以字节为单位），定义见[播放器缓冲区核算](#player-buffer-accounting)

- `player@v1_support`: object
  - `supported_formats`: object[] - non-empty list of supported audio formats in priority order (first is preferred)
    - `codec`: 'opus' | 'flac' | 'pcm' - codec identifier. Servers MUST ignore entries whose `codec` they do not recognize, also when that leaves none
    - `channels`: integer - supported number of channels, range 1-8 (e.g., 1 = mono, 2 = stereo); 1 or 2 for `'opus'`
    - `sample_rate`: integer - sample rate in Hz (e.g., 44100)
    - `bit_depth`: integer - bit depth for this format (e.g., 16, 24); meaningful for `'pcm'` and `'flac'` only, ignored for `'opus'`
  - `buffer_capacity`: integer - maximum total size in bytes of outstanding audio chunks, as defined in [Player buffer accounting](#player-buffer-accounting)

Servers MUST support `'flac'` at every combination of a `bit_depth` of 16 or 24, 1 or 2 `channels`, and a `sample_rate` of 44100 or 48000, MUST support `'pcm'` at the same combinations with a `bit_depth` of 16, and MAY support other formats, including `'opus'`. Players are not told which codecs a server supports; the server selects only among the formats it can produce, as described below. A server that can produce none of the `supported_formats` entries SHOULD NOT activate `player@v1`.

**Note:** Opus is covered by third-party patents. Implementers that ship `'opus'` in a commercial product are responsible for any license fees that apply; the patent pool does not target open-source software distributed independently from a hardware device.

**PCM 编码约定：** 对于 `pcm` 编解码器，采样被编码为小端序有符号整数（二进制补码）。24 位采样按每个采样 3 字节打包。

**PCM encoding convention:** For the `'pcm'` codec, samples are encoded as little-endian signed integers (two's complement). 24-bit samples are packed as 3 bytes per sample.

- `pcm`：任意整数个 PCM 帧（一帧 = 所有声道上的一个采样），按声道交错排列，按上述约定编码。`codec_header` 不存在。
- `flac`：一个或多个完整的 FLAC 帧。`codec_header` 为必需，其中包含 `fLaC` 流标记，后接 STREAMINFO 元数据块。
- `opus`：每个块恰好一个 Opus 数据包（[RFC 6716](https://www.rfc-editor.org/rfc/rfc6716)），无容器。`codec_header` 不存在；解码器根据 [`stream/start`](#server--client-streamstart) 中协商的 `sample_rate` 和 `channels` 进行配置。

- `'pcm'` - any whole number of PCM frames (one frame = one sample across all channels), interleaved by channel, encoded per the convention above. `codec_header` is absent.
- `'flac'` - one or more complete FLAC frames. `codec_header` is required and carries the `fLaC` stream marker followed by the STREAMINFO metadata block.
- `'opus'` - exactly one Opus packet ([RFC 6716](https://www.rfc-editor.org/rfc/rfc6716)) per chunk, with no container. `codec_header` is absent; the decoder is configured from the negotiated `sample_rate` and `channels` in [`stream/start`](#server--client-streamstart).

### 客户端 → 服务器：`client/state` player 对象

### <a id="client--server-clientstate-player-object"></a><a id="section-12.2"></a>12.2. Client → Server: `client/state` player object

只要 `player` 状态对象中有任何字段发生变化，就必须发送状态更新，包括音量通过 `server/command` 或设备控件被更改的情况。

- `player`：对象
  - `volume?`：整数 - 范围 0-100，若 'volume' 位于 `supported_commands` 中则必须包含
  - `muted?`：布尔值 - 静音状态，若 'mute' 位于 `supported_commands` 中则必须包含
  - `output_delay_ms`：整数 - 输出延迟，单位为毫秒（0-5000）
  - `required_lead_time_ms`：非负整数 - 启动前置时间的最小值，单位为毫秒（例如编解码器初始化、解码预热、音频后端缓冲、DAC 延迟）。从启动/重启触发信号的服务器发送时间（[`stream/start`](#server--client-streamstart) 或 [`stream/clear`](#server--client-streamclear) 中的 `server_transmitted` 字段）起，到第一个可完整播放的音频块的播放时间戳为止。服务器将其视为提示，可以给出更少的前置时间（参见[服务器音频发送约束](#server-audio-send-constraints)）。
  - `min_buffer_ms`：非负整数 - 播放期间请求的最小持续缓冲时长，单位为毫秒（主要用于直播流），用于吸收网络抖动以及持续的解码/播放时序偏差。参见[测量时序参数](#client--server-clientstate-player-object)。
  - `supported_commands`：字符串[] - 'volume'、'mute'、'set_output_delay' 的子集；当播放器不接受任何命令时为空
  - `format?`：对象 - 播放器当前首选的格式，必须是 [`supported_formats`](#client--server-clienthello-playerv1-support-object) 中的条目之一。缺省表示没有覆盖的偏好。参见[格式选择规则](#client--server-clienthello-playerv1-support-object)。
    - `codec`：'opus' | 'flac' | 'pcm' - 编解码器标识符
    - `channels`：整数 - 声道数（例如 1 = 单声道，2 = 立体声）
    - `sample_rate`：整数 - 采样率，单位为 Hz（例如 44100、48000）
    - `bit_depth`：整数 - 位深（例如 16、24）；仅对 `pcm` 和 `flac` 有意义，`opus` 则忽略

The `player` object in [`client/state`](#client--server-clientstate) has this structure:

- `player`: object
  - `volume?`: integer - range 0-100, required if `'volume'` is in `supported_commands`
  - `muted?`: boolean - mute state, required if `'mute'` is in `supported_commands`
  - `output_delay_ms`: integer - output delay in milliseconds, range 0-5000
  - `required_lead_time_ms`: integer - minimum startup lead time in milliseconds (e.g., codec init, decode warmup, audio backend buffering, DAC latency), non-negative. Measured from the server transmit time of the start/restart trigger (the `server_transmitted` field in [`stream/start`](#server--client-streamstart) or [`stream/clear`](#server--client-streamclear)) to the playback timestamp of the first audio chunk that can be played in full. The server treats this as a hint and MAY give less lead, except for a `stream/clear` with `from_timestamp` (see [Server audio send constraints](#server-audio-send-constraints))
  - `min_buffer_ms`: integer - requested minimum ongoing buffer duration in milliseconds, range 0-5000, during playback (primarily for live streams), used to absorb network jitter and ongoing decode/playback timing variance. See [Measuring timing parameters](#client--server-clientstate-player-object)
  - `supported_commands`: string[] - subset of: `'volume'`, `'mute'`, `'set_output_delay'`, `'set_multichannel_group'`, empty when the player accepts no commands
  - `format?`: object - the format the player currently prefers, which MUST be one of the entries in [`supported_formats`](#client--server-clienthello-playerv1-support-object), absent when it has no overridden preference. See [format-selection rules](#client--server-clienthello-playerv1-support-object)
    - `codec`: 'opus' | 'flac' | 'pcm' - codec identifier. Servers MUST treat a `format` whose `codec` they do not recognize as absent
    - `channels`: integer - number of channels (e.g., 1 = mono, 2 = stereo)
    - `sample_rate`: integer - sample rate in Hz (e.g., 44100, 48000)
    - `bit_depth`: integer - bit depth (e.g., 16, 24); meaningful for `'pcm'` and `'flac'` only, ignored for `'opus'`
  - `multichannel_group?`: object - the [multichannel group](#multichannel-groups) this player is a member of, absent when it is a member of none
    - `id`: string - identifier of the multichannel group: 32 bytes, base64url-encoded without padding (43 characters). Whoever forms the multichannel group, a server or the device itself, MUST draw them from a [CSPRNG](#definitions). A value that is not 43 base64url characters is a protocol error: the receiver MUST close the connection
    - `name?`: string - friendly name of the multichannel group, [plain text](#definitions), absent when the multichannel group has no name. MUST be at most 64 bytes in UTF-8
    - `speakers`: object[] - the speakers this player drives in the multichannel group, 1-8 entries, in the order of the channels in its stream
      - `channel`: string - the [channel](#multichannel-groups) the speaker plays. MUST be at most 32 bytes in UTF-8

**Supported commands:** `supported_commands` advertises settability, not reportability. It lists the commands the server MAY send, and a player MAY report `volume` or `muted` without offering the matching command: an amplifier with a physical volume knob reports the position it is set to but cannot be set remotely. Capability also cannot be inferred from field presence, since `output_delay_ms` is never optional, whether or not `'set_output_delay'` is offered. A server MUST NOT treat a reported `volume` or `muted` as settable while the matching command is absent from `supported_commands`, though it MAY still surface the reported value as read-only. A player MAY likewise report a `multichannel_group` without listing `'set_multichannel_group'`, such as one set up in its firmware. A server MUST NOT treat that multichannel group as settable, though it MAY still use it as reported. A player that holds a [pairing record](#pairing-records) MUST NOT list `'set_multichannel_group'` on an [unpaired session](#definitions), as for [`'set_name'`](#server--client-servercommand). Servers MUST ignore `supported_commands` entries they do not recognize.

**Output delay:** The default is 0, meaning audio exits the device's audio port at the timestamp. `output_delay_ms` compensates for additional delay beyond the port (external speakers, amplifiers); it does not cover processing delays before the port (DAC latency, audio buffers), which the client compensates itself. Negative values are not supported and should never be required for any compliant implementation. Clients MUST persist `output_delay_ms` locally across reboots and server reconnections. Clients MAY update `output_delay_ms` and `supported_commands` when audio output changes (e.g., external speaker connected), persisting separate delays per output. A server SHOULD send `'set_output_delay'` only when its operator changes the output delay. A client that holds a [pairing record](#pairing-records) MUST NOT list `'set_output_delay'` on an [unpaired session](#definitions). A client that holds none MAY list it there, until it is paired. Decreasing `output_delay_ms` moves output later and can temporarily leave more audio buffered than `buffer_capacity`, because the server may already have sent audio using the previous delay. Clients MUST remain operational when handling this temporary excess. They MAY drop audio and resynchronize, and SHOULD avoid audible interruptions.

**时序参数：** 客户端可以随时更新 `required_lead_time_ms` 和 `min_buffer_ms`（例如在预热完成后通过实测得到前置时间之后，或当网络条件发生变化时）。[`stream/clear`](#server--client-streamclear)（定位跳转或曲目跳转）是在已运行的流水线上重启，因此它通常比开始新流的 [`stream/start`](#server--client-streamstart) 需要更少的预热。在流运行期间，客户端可以调低其报告的 `required_lead_time_ms`，并在下一个流开始之前再次调高。服务器必须将更新后的值纳入后续播放时序的考量。在更改所报告的时序参数之前，客户端应当在本地对测量结果进行去抖动处理，仅在条件变化看起来具有持续性时才更新，而不是因瞬时波动而更新。

**Timing parameters:** Clients MAY update `required_lead_time_ms` and `min_buffer_ms` at any time (e.g., after empirically measuring lead time post-warmup, or when network conditions change). A [`stream/clear`](#server--client-streamclear) without `from_timestamp` (seek or track jump) restarts on an already-running pipeline, so it often needs less warmup than a [`stream/start`](#server--client-streamstart) that begins a new stream. A client MAY lower its reported `required_lead_time_ms` while a stream is running and raise it again before the next one begins. While a stream is running, the reported value MUST be at least the most audio the client can have buffered in its audio backend (e.g., a driver or hardware buffer) that still plays after a [`stream/clear`](#server--client-streamclear-player). Servers MUST factor in updated values for subsequent playback timing. Clients SHOULD debounce measurements locally before changing the reported timing parameters, updating them only after a shift in conditions appears sustained, not on transient fluctuations.

**Measuring timing parameters:** A player derives `min_buffer_ms` from the distribution of arrival delay across audio chunks. Every chunk carries [`send_ahead`](#server--client-audio-chunks-binary); a chunk's delay is `arrival - compute_client_time(timestamp - send_ahead)`, where `arrival` is the player's local receive time (see [Receive timestamps](#receive-timestamps)) and `compute_client_time` is the [time filter](#clock-synchronization)'s server-to-local mapping. Players SHOULD size `min_buffer_ms` from the upper tail of the distribution, measured over a window long enough to include intermittent interference. `required_lead_time_ms` is not derivable from this distribution alone: it is measured from a start trigger, and the chunks following a [`stream/start`](#server--client-streamstart) that begins buffering from empty arrive under burst conditions that do not represent steady-state delay.

### 服务器 → 客户端：`server/command` player 对象

### <a id="server--client-servercommand-player-object"></a><a id="section-12.3"></a>12.3. Server → Client: `server/command` player object

Request the player to perform an action (e.g., change volume or mute state).

请求播放器执行某个操作，例如更改音量或静音状态。

- `player`: object
  - `command`: 'volume' | 'mute' | 'set_output_delay' | 'set_multichannel_group' - MUST be listed in `supported_commands` from the latest player state the server received in [`client/state`](#client--server-clientstate-player-object); commands absent from the client's current `supported_commands` are ignored by the client
  - `volume?`: integer - volume range 0-100, required if `command` is `'volume'`, absent otherwise
  - `mute?`: boolean - true to mute, false to unmute, required if `command` is `'mute'`, absent otherwise
  - `output_delay_ms?`: integer - delay in milliseconds, range 0-5000, required if `command` is `'set_output_delay'`, absent otherwise
  - `multichannel_group?`: object - the multichannel group to store, structured like the [`multichannel_group`](#client--server-clientstate-player-object) field of the player state, only if `command` is `'set_multichannel_group'`, where leaving it out removes the stored multichannel group

### 服务器 → 客户端：`stream/start` player 对象

### <a id="server--client-streamstart-player-object"></a><a id="section-12.4"></a>12.4. Server → Client: `stream/start` player object

- `player`：对象
  - `codec`：'opus' | 'flac' | 'pcm' - 将使用的编解码器
  - `sample_rate`：整数 - 将使用的采样率
  - `channels`：整数 - 将使用的声道数
  - `bit_depth`：整数 - 将使用的位深；`opus` 则忽略
  - `codec_header?`：字符串 - 按标准 Base64 编码的编解码器头部，必要时提供（例如 FLAC）

- `player`: object
  - `codec`: 'opus' | 'flac' | 'pcm' - codec to be used
  - `sample_rate`: integer - sample rate to be used
  - `channels`: integer - channels to be used
  - `bit_depth`: integer - bit depth to be used; ignored for `'opus'`
  - `codec_header?`: string - codec header encoded as standard Base64, if necessary (e.g., FLAC)

当 `player` 对象更改活动流的格式时，在此消息之前发送的块使用之前的格式，在此消息之后发送的块使用新格式。服务器必须为新格式的第一个块打上时间戳，使其在现有时间线上紧随前一格式的最后一个块，并且不得重发已发送过的音频。

When the `player` object changes the format of an active stream, chunks sent before this message are in the previous format and chunks sent after it are in the new format. Servers SHOULD timestamp the first chunk in the new format to start where the last chunk in the previous format ends on the existing timeline, MUST NOT timestamp it to start earlier, and MUST NOT resend audio already sent.

Clients MUST keep buffered chunks and decode each chunk in the format that was in effect when it was received, and SHOULD switch their output between formats without adding a gap. A player that cannot switch its output between the formats it lists without a gap SHOULD list a single `sample_rate` and `channels` in [`supported_formats`](#client--server-clienthello-playerv1-support-object), in which case the server resamples for it.

### <a id="server--client-streamclear-player"></a><a id="section-12.5"></a>12.5. Server → Client: `stream/clear` player

When [`stream/clear`](#server--client-streamclear) includes the `player` role, clients MUST clear all buffered audio chunks and continue with chunks received after this message.

When the message carries `from_timestamp`, clients MUST instead discard only the buffered chunks whose timestamp is at or after `from_timestamp`, keep playing the earlier chunks without interruption, and continue with chunks received after this message. Discarded chunks count as never sent. If audio at or after `from_timestamp` is already buffered in the client's audio backend and the client cannot discard it, that audio still plays, and the client MUST drop the audio of chunks received after this message up to where it ends. The first chunk after this message can therefore have an earlier timestamp than chunks received before it. The clear does not change the stream's format: chunks after it use the format of the latest `stream/start`. Servers MUST set `from_timestamp` to the timestamp of a chunk they sent in the current stream, and SHOULD timestamp the first chunk after this message to start at `from_timestamp` and MUST NOT timestamp it to start earlier.

### <a id="server--client-audio-chunks-binary"></a><a id="section-12.6"></a>12.6. Server → Client: Audio chunks (binary)

Servers MUST NOT send audio chunks outside an active player stream.

- 字节 0：消息类型 `4`（uint8）
- 字节 1-8：时间戳（大端序 int64）- 按服务器时钟计、第一个采样应当输出的时间，单位为微秒
- 字节 9-12：send_ahead（大端序 uint32）- 从服务器发送此消息到 `timestamp` 的微秒数
- 其余字节：已编码的音频帧

- Byte 0: message type `4` (uint8)
- Bytes 1-8: timestamp (big-endian int64) - server clock time in microseconds when the first sample should be output
- Bytes 9-12: send_ahead (big-endian uint32) - microseconds from the server's transmission of this message to `timestamp`
- Rest of bytes: encoded audio

An audio chunk shorter than 13 bytes is a protocol error: the client MUST close the connection.

`send_ahead` 报告服务器在发送该块时手中所持有的提前量：其发送时间在服务器时钟下为 `timestamp - send_ahead`，取法如[发送时间戳](#transmit-timestamps)所述。该字段采用饱和处理而非回绕：当服务器的发送时刻达到或晚于 `timestamp` 时，必须发送 `0`；当真实提前量超出该字段所能表示的范围（约 71 分钟）时，必须发送 `4294967295`。这两个饱和值都表示未测得任何提前量，而不是提前量为该数值，因此播放器不得将携带任一值的块用作延迟样本。

`send_ahead` 不具有任何调度含义，且不得影响块的播放时间；播放器仅用它来测量到达延迟（参见[测量时序参数](#client--server-clientstate-player-object)）。
## 播放同步

本节定义了要求所有实现都必须提供良好体验的规则，使播放能够在多个扬声器之间无缝保持同步。虽然实现可以自行选择策略，但本节描述了播放器必须满足的最低要求。有关符合要求的推荐策略，请参阅下文的[建议的校正策略](#suggested-correction-strategy)小节。

## <a id="multichannel-groups"></a><a id="section-13"></a>13. Multichannel groups

A [multichannel group](#definitions) is stored on each of its members, so every server can find it without the operator setting it up again. A server stores it with `'set_multichannel_group'`, which replaces the stored multichannel group as a whole, or removes it when the command carries no `multichannel_group`. The client MUST persist its multichannel group across reboots and server reconnections and report it in [`multichannel_group`](#client--server-clientstate-player-object). A server SHOULD send `'set_multichannel_group'` only when its operator changes the multichannel group, also to a member that missed that change while disconnected. When servers disagree, the last `'set_multichannel_group'` the client received wins.

A multichannel group does not change what the client plays. The client plays the stream the server sends, as any player, and MUST NOT select or remap channels itself.

**Channels:** A `channel` names one of the speaker positions of the FLAC channel mask ([RFC 9639 section 8.6.2](https://www.rfc-editor.org/rfc/rfc9639#section-8.6.2)):

- `'front_left'`, `'front_right'` - also the left and right channels of stereo audio
- `'front_center'` - also the center channel of 3-channel audio
- `'lfe'` - low-frequency effects, played by a subwoofer
- `'back_left'`, `'back_right'` - also the surround channels of 5- and 6-channel audio
- `'front_left_of_center'`, `'front_right_of_center'`
- `'back_center'`
- `'side_left'`, `'side_right'`
- `'top_center'`
- `'top_front_left'`, `'top_front_center'`, `'top_front_right'`
- `'top_rear_left'`, `'top_rear_center'`, `'top_rear_right'`

Several speakers MAY play the same channel, such as two subwoofers. A `channel` the receiver does not recognize is not an error: a client stores and reports it unchanged, and a server sends that speaker silence.

**Server behavior:** A server MAY ignore multichannel groups and use each player on its own. A server that uses them:

- Forms a multichannel group only from players that list `'set_multichannel_group'` in `supported_commands`, and gives a player more than one speaker only when its `supported_formats` include a format with that many channels. It draws a new `id` and sends `'set_multichannel_group'` to every member. The `id` stays the same while the multichannel group exists, also when its name, members, or channels change.
- Treats the players that report the same `id` as one multichannel group, including one that another server formed or that was set up on the players. It uses the reported values and does not ask the operator to set up the multichannel group again.
- Plays to a multichannel group by putting its available members in one [group](#definitions). Leaving that group, through `available: false`, `client/leave`, or `'switch'`, follows the same rules as for any client and does not remove a member from its multichannel group.
- Sends each member a stream with one channel per entry of its `speakers`, carrying their channels in that order. A member with a single speaker MAY instead get a stream with more channels that all carry its channel.
- Keeps the multichannel group while a member is disconnected or unavailable. When no available member plays a channel of the audio, the server SHOULD either mix that channel into the channels of the other members or send a member the stream it would get outside a multichannel group. For example, while one player of a stereo pair is away, the other plays both channels.
- Removes a multichannel group by sending every member a `'set_multichannel_group'` without `multichannel_group`, and removes a single member the same way. A member that misses a change to its multichannel group while disconnected still reports the old values when it comes back, and the server SHOULD then send it the change. A multichannel group whose members do not list `'set_multichannel_group'` can only be changed on the device.
- Treats members that report different names for the same `id`, such as after a rename one of them missed, as one multichannel group, and MAY show any of these names.

## <a id="playback-synchronization"></a><a id="section-14"></a>14. Playback synchronization

- **不可闻的校正：**在稳态下，单次校正不得在正常收听过程中产生可听见的噪声、颤音或失真。
- **最大速度偏差：**有效播放速度必须保持在正常速度的 ±0.5% 以内，以 150 ms 的滑动平均值测量。这限制了连续（稳态）校正。在干扰（启动、缓冲区欠载（buffer underrun），或误差过大而无法平滑校正）之后的一次性离散重新同步不属于速度偏差，可予豁免；此类事件必须保持罕见。

### <a id="correction-quality"></a><a id="section-14.1"></a>14.1. Correction quality

- **Steady state:** Playback is in steady state from 10 seconds after the last disturbance. Disturbances are a new connection, a [`stream/start`](#server--client-streamstart) that begins buffering from empty, a [`stream/clear`](#server--client-streamclear) without `from_timestamp`, recovery from a buffer underrun, a change to [`output_delay_ms`](#client--server-clientstate-player-object), a change of the audio output device or its latency, and a time filter update that moves the [error](#sync-accuracy) outside ±1 ms.
- **Inaudible corrections:** In steady state, individual corrections MUST NOT produce audible noise, warble, or distortion during normal listening.
- **Maximum speed deviation:** The effective playback speed MUST stay within ±0.5% of normal speed, measured as a sliding average over 150 ms. This bounds continuous correction. A discrete one-shot resynchronization outside steady state is not a speed deviation and is exempt.
- **Soft correction:** When the [error](#sync-accuracy) leaves ±1 ms during playback and the speed cap allows bringing it back within ±1 ms in 10 seconds, players SHOULD soft-correct it instead of resynchronizing in one shot.

### <a id="sync-accuracy"></a><a id="section-14.2"></a>14.2. Sync accuracy

Sync accuracy is measured at the audio output, against what the time filter predicts the local time should be (not against the true server clock). Use of the [time filter](#clock-synchronization) is required to meet these minimum standards. The error is the absolute difference between when a sample actually plays in the client's local clock and the local time the time filter predicts for that sample's server timestamp, minus the configured [`output_delay_ms`](#client--server-clientstate-player-object).

### 启动行为

- **Accuracy floor:** In steady state, implementations MUST keep this error within ±1 ms.
- **Accuracy target:** Implementations SHOULD aim for ±0.5 ms.
- Clients subtract their [`output_delay_ms`](#client--server-clientstate-player-object) from server timestamps before scheduling playback.
- Audio chunks may arrive with timestamps in the past due to network delays or buffering; clients SHOULD drop these late chunks to maintain sync.

### <a id="startup-behavior"></a><a id="section-14.3"></a>14.3. Startup behavior

[`required_lead_time_ms`](#client--server-clientstate-player-object) 和 [`min_buffer_ms`](#client--server-clientstate-player-object) 通过 [`client/state`](#client--server-clientstate-player-object) 上报。播放器应该上报在预期条件下能够可靠防止缓冲区欠载和流开头被截断的最低值，以确保实时应用获得尽可能低的延迟。播放器应该将预期的网络延迟/抖动（在局域网/Wi-Fi 上较小，对远程或高延迟客户端较大）计入这两个值，并且两者均不得包含 `output_delay_ms`；服务器在计算提前发送量（send-ahead）时会单独应用 `output_delay_ms`。

### <a id="server-audio-send-constraints"></a><a id="section-14.4"></a>14.4. Server audio send constraints

### 播放器缓冲记账

- **Chunk duration bounds:** A server MUST NOT send an audio chunk longer than 150 ms, and SHOULD NOT send one shorter than 15 ms (the final chunk of a stream or the chunk before a format change MAY be shorter).
- The server sends audio to late-joining clients with future timestamps only, allowing them to buffer and start playback in sync with existing clients.
- After a [`stream/start`](#server--client-streamstart) that begins buffering from empty (a new stream, or the first after a [`stream/end`](#server--client-streamend)) or a [`stream/clear`](#server--client-streamclear) without `from_timestamp`, servers MUST schedule the first audio timestamp far enough in the future to satisfy each player's minimum send-ahead specified below. An in-place `stream/start` configuration update on an active stream continues the existing timeline and does not re-apply the startup lead. For live streams the buffer cannot grow after playback begins, so the lead must already be reached before the first chunk plays. A `stream/clear` with `from_timestamp` also continues the existing timeline, and servers MUST set `from_timestamp` at least the larger of `min_buffer_ms` and `required_lead_time_ms`, plus `output_delay_ms`, after its `server_transmitted`.
- Servers factor in each client's [`output_delay_ms`](#client--server-clientstate-player-object) when calculating how far ahead to send audio, keeping effective buffer headroom constant.
- `required_lead_time_ms` is a hint that keeps the start of the stream from being cut off. The server schedules the first chunk at least `min_buffer_ms + output_delay_ms` ahead, and SHOULD extend the lead toward `required_lead_time_ms` only when doing so adds no latency, i.e., for buffered sources but not live streams.
- For grouped playback, use a common send-ahead equal to the maximum per-player send-ahead across grouped players. Recompute when players join, leave, or update their timing parameters.
- When the maximum decreases mid-stream (player leaves group, or updates timing), the server MAY keep the current send-ahead unchanged or reduce it toward the new maximum. The choice depends on implementation priorities (lowest latency vs. glitchless audio).
- Especially for live streams, servers MUST schedule timestamps so each player's queued audio duration stays at or above its `min_buffer_ms`. `buffer_capacity` is a hard per-player byte cap and may reduce the effective queued duration below the requested `min_buffer_ms` when the negotiated codec's byte rate would otherwise exceed it.
- When timing updates or joining players increase the required send-ahead during live playback, players MAY temporarily fall below their requested `min_buffer_ms`. The server SHOULD restore the requested minimum, subject to `buffer_capacity`.
- For buffered streams, prefer filling each player's queue near `buffer_capacity` to maximize stability.
- Servers MUST NOT send audio that would exceed `buffer_capacity` under the accounting rules below.
- Servers MAY rate-limit, debounce, or coalesce a player's timing updates to prevent disruption from frequent or small changes.

### <a id="player-buffer-accounting"></a><a id="section-14.5"></a>14.5. Player buffer accounting

### 建议的校正策略

To calculate completion time, convert the latest `output_delay_ms` received in `client/state` to microseconds and subtract it from the timestamp plus duration. Calculate duration in microseconds from decoded samples per channel and the sample rate under which the chunk was sent. The count starts empty. Sending a player `stream/clear` without `from_timestamp` or a `stream/end` resets it, removing previously sent chunks. A `stream/clear` with `from_timestamp` removes only the chunks it discards. A delay update recalculates completion times for all chunks sent since the last reset, including previously excluded chunks. An in-place `stream/start` does not reset the count or change earlier chunks' durations.

### <a id="suggested-correction-strategy"></a><a id="section-14.6"></a>14.6. Suggested correction strategy

#### 采样删除与插入

播放器按照解码帧的服务器时间戳（由[时间过滤器](#clock-synchronization)转换为本地时间）进行渲染，并通过偶尔删除或复制整个帧来校正累积的漂移。在现实的时钟漂移下，这些校正幅度小且不频繁（每秒几次），且单次校正不可闻。“帧”是指所有声道上的一个采样（例如一个立体声对）。

#### <a id="sample-deletion-and-insertion"></a><a id="section-14.6.1"></a>14.6.1. Sample deletion and insertion

The player renders decoded frames at their server timestamps translated to local time by the [time filter](#clock-synchronization), and corrects accumulated drift by occasionally deleting or duplicating whole frames. At realistic clock drift these corrections are small and infrequent (a few per second) and individually inaudible. A **frame** is one sample across all channels (e.g., one stereo pair).

**Soft correction:** Per decoded chunk:

1. Measure the time error between when the chunk is scheduled to play (its server timestamp via the time filter) and where the renderer will reach it in the output buffer.
2. If the absolute error is below the dead band (~100 µs), output the chunk unchanged.
3. Otherwise correct by `N` frames: if playback is running late (the chunk reaches the output after its scheduled local time), drop `N` frames to catch up; if running early, duplicate `N` frames to wait. Residual error beyond the step carries to the next chunk.

**Choosing N:** Use the smallest `N` that keeps up with drift, scaled to hold the step duration constant across sample rates: `N = max(1, round(21 µs × sample_rate_hz / 1000000))` (N=1 at 44.1 and 48 kHz, 2 at 96 kHz, 4 at 192 kHz). This example limits each chunk's correction to ±0.5%: `N ≤ floor(0.005 × samples_in_chunk)`. Keep `N` small; at realistic drift any `N` in this range stays masked. Raise `N` up to this limit when a larger error needs it to come back within ±1 ms in 10 seconds.

设备（device）可以同时实现 `source` 和 `player` 角色（例如，具有转发到 Sendspin 的本地 AUX 输入的扬声器）。此类设备不得在本地播放其捕获的输入。与每个播放器一样，它仅输出服务器分发的流，因此其输出与组中的其余部分保持同步。

**Large errors and startup:** When the error is too large for soft correction to bring back within ±1 ms in 10 seconds, or on a new connection, [`stream/start`](#server--client-streamstart), [`stream/clear`](#server--client-streamclear) without `from_timestamp`, or recovery from underrun, snap to the correct position in one shot instead of soft-correcting: if playback is late, drop a leading prefix equal to the excess; if early, insert silence of the equivalent duration.

## <a id="source-messages"></a><a id="section-15"></a>15. Source messages
This section describes messages specific to clients with the `source` role, which capture audio from a local input (e.g., AUX/line-in, turntable preamp, Bluetooth receiver, or microphone) and stream it to the server. Unlike other roles, a source sends audio to the server; the server remains the single place that resamples, transcodes, mixes, buffers, and distributes audio to output players. Sources stay simple: they capture and encode audio, report whether they have input audio to offer, and stream timestamped audio chunks.

**未配对访问：** 由于 `source@v1` 将服务器的音频堆栈暴露给任意输入，因此为未经身份验证的设备激活它需要明确的[批准](#unpaired-access)。设备的其他使用（例如在其上开始播放）所隐含的批准不适用于 `source@v1`：在明确批准之前，服务器会将该角色排除在 [`active_roles`](#server--client-serveractivate) 之外。具有麦克风等隐私敏感输入的客户端在出厂时应禁用未配对访问：否则捕获的音频将被网络上的任何人访问。

### 客户端 → 服务器：`client/hello` source@v1 支持对象

A source client uses the same [clock synchronization](#clock-synchronization) mechanism as all clients. It timestamps each binary source audio chunk in the server time domain by inverting the filter's server-to-local mapping (`t_local = compute_client_time(t_server)`): for a capture at local time `t_capture` it sends the `t_server` that maps to it. The mapping is linear in the filter's offset and drift, so this inverse is well-defined; apply both offset and drift, not offset alone.

- `source@v1_support`：对象
  - `features?`：对象 - 可选的功能提示
    - `line_sense?`：布尔值 - 如果源报告 `signal` 则为 true

### <a id="server--client-serverhello-sourcev1-support-object"></a><a id="section-15.1"></a>15.1. Server → Client: `server/hello` source@v1 support object

### 客户端 → 服务器：`client/state` 源对象

- `source@v1_support`: object
  - `supported_codecs`: string[] - non-empty list of codecs the server accepts in `client-stream/start`, each `'opus'`, `'flac'`, or `'pcm'`; MUST include `'flac'` and `'pcm'`

- `source`：对象
  - `signal?`：'present' | 'absent' - 可选的线路感应/信号存在，仅在支持 'line_sense' 时有效

Servers MUST accept `'flac'` and `'pcm'` input and MAY accept `'opus'`. A server that supports the `source@v1` role MUST list the codecs it accepts in the [`source@v1_support`](#server--client-serverhello-sourcev1-support-object) object of `server/hello`. A source MUST announce only a listed codec in `client-stream/start` and MUST be able to produce `'flac'` or `'pcm'`, so that it shares a codec with every server.

**Note:** Opus is covered by third-party patents. Implementers that ship `'opus'` in a commercial product are responsible for any license fees that apply; the patent pool does not target open-source software distributed independently from a hardware device.

A source announces its input format in [`client-stream/start`](#client--server-client-streamstart-source-object); beyond the server's codec list there is no negotiation. Servers MUST accept `'flac'` and `'pcm'` at every combination of a `bit_depth` of 16 or 24, 1 or 2 `channels`, and a `sample_rate` of 16000, 44100, or 48000, and MAY accept other formats. A source SHOULD announce a format within this set.

While the `source` role is active, a server that does not accept an announced format, including one announced to replace the format of an open input stream, MUST send `command: 'stop'` with `unsupported_format: true`. A source that receives this `'stop'` MUST announce a format within this set in later `client-stream/start` messages, or decline the start if it cannot produce one. A server that still wants the input stream SHOULD send `command: 'start'` again once it receives the `client-stream/end` that follows this `'stop'`, and SHOULD NOT do so after a second such `'stop'`.

### <a id="client--server-clientstate-source-object"></a><a id="section-15.2"></a>15.2. Client → Server: `client/state` source object

[`server/command`](#server--client-servercommand) 中的 `source` 对象具有以下结构：

- `source`: object
  - `signal`: 'present' | 'absent' - whether the source currently has input audio to offer
  - `supported_commands?`: string[] - commands the source accepts besides `'start'` and `'stop'`, subset of: `'set_name'`, absent when it accepts none. Servers MUST ignore entries they do not recognize
  - `name?`: string - name of the input, such as "Record player", [plain text](#definitions), absent when the input has no name. MUST be at most 64 bytes in UTF-8

### <a id="server--client-servercommand-source-object"></a><a id="section-15.3"></a>15.3. Server → Client: `server/command` source object

- `command` 控制此源是否向服务器流式传输：
  - `start`：服务器请求源打开输入流。该命令最多授权一次打开。客户端应立即发送 `client-stream/start`，然后发送源音频块。
  - `stop`：服务器请求源停止流式传输。客户端必须清除任何待处理的启动授权，停止发送源音频块，并且如果其输入流已打开，则发送 `client-stream/end`。

- `source`: object
  - `command`: 'start' | 'stop' | 'set_name' - `'set_name'` MUST be listed in `supported_commands` from the latest source state the server received in [`client/state`](#client--server-clientstate-source-object); a `'set_name'` absent from the client's current `supported_commands` is ignored by the client
  - `unsupported_format?`: boolean - true if the server does not accept the announced format, only if `command` is `'stop'`
  - `name?`: string - new name of the input, [plain text](#definitions), required if `command` is `'set_name'`, absent otherwise. MUST be at most 64 bytes in UTF-8. An empty string removes the name

#### <a id="source-command-semantics"></a><a id="section-15.3.1"></a>15.3.1. Source command semantics

- `command` controls whether this source streams to the server:
  - `'start'` - the server requests the source to open an input stream. The command authorizes at most one opening. The client SHOULD promptly send `client-stream/start` and then send source audio chunks, or decline the start.
  - `'stop'` - the server requests the source to stop streaming. The client MUST clear any pending start authorization, stop sending source audio chunks and, if its input stream is open, send `client-stream/end`.

A `'start'` received while a start authorization is pending or the input stream is open has no effect: it MUST NOT restart the stream or authorize a later reopening. A `'stop'` received with no pending start authorization and no open input stream is ignored.

A client MAY decline a pending start authorization: it clears the authorization and sends `client-stream/end` without opening an input stream. The server treats a `client-stream/end` that lists `source` or omits `roles`, received while no input stream is open, as a decline.

The server MUST NOT send `'start'` unless the `source` role is active, `'playback'` is in the connection's [`activities`](#server--client-serveractivate), it has received the source object in the [`client/state`](#client--server-clientstate) update required by that activation, and the latest `client/state` it received reports `available: true`.

A client MUST ignore `'start'` received while it is unavailable or while `'playback'` is not in the connection's `activities`. Becoming available again does not resume streaming without a new `'start'`.

**Input name:** `'set_name'` names the input, apart from the [`name`](#client--server-clienthello) of the client: a speaker called "Living Room" can have an input called "Record player". The client MUST persist the name across reboots and server reconnections and report it in `name` on each of its connections. A server SHOULD send `'set_name'` only when its operator changes the input name. A client that holds a [pairing record](#pairing-records) MUST NOT list `'set_name'` on an [unpaired session](#definitions), as for the client's [`'set_name'`](#server--client-servercommand). `'set_name'` does not start or stop the input stream. A source whose input is fixed, such as an optical input, MAY report a `name` without listing `'set_name'`.

#### <a id="default-streaming-behavior"></a><a id="section-15.3.2"></a>15.3.2. Default streaming behavior

The default after the handshake is `'stop'`: a source MUST NOT stream until it receives `command: 'start'` from the server. The server is the only party that initiates streaming. A `client-stream/start` that opens an input stream without a corresponding server `'start'` is a protocol error: the server MUST close the connection.

Servers MUST NOT treat an otherwise valid `client-stream/start` as unsolicited solely because the corresponding `'start'` was sent before the server received the preceding `client-stream/end` or availability update. The command may have reached the client after that transition.

Streaming state is per-connection: a previously sent `'start'` does not survive reconnection, and a server that still wants the stream MUST send `command: 'start'` again.

A source reports `signal` in [`client/state`](#client--server-clientstate). It sets it from operator actions, such as a button or a sharing toggle, from detecting audio on its input, or from both. A source fed by another device through an audio-only connection, such as an analog line-in, SHOULD detect from the input audio whether that device is playing. The server MAY use a change to `'present'` as a hint to send `command: 'start'` and a change to `'absent'` as a hint to send `command: 'stop'`, but the decision is server policy. The first `signal` the server receives after the `source` role is activated, or after the client reports `available: true` again, counts as a change.

When the client receives a [`server/activate`](#server--client-serveractivate) removing `source` from `active_roles` or dropping `'playback'` from `activities`, it MUST clear any pending start authorization, stop sending chunks, and send `client-stream/end` if its input stream is open. After reactivation, the client MUST NOT resume streaming until it receives a new `'start'`.

A source that becomes unavailable MUST clear any pending start authorization. If its input stream is open, it MUST stop sending source audio chunks and send `client-stream/end` before reporting [`available: false`](#external-source-handling) in `client/state`. The server treats the transition as an implicit `'stop'`.

### <a id="client--server-client-streamstart-source-object"></a><a id="section-15.4"></a>15.4. Client → Server: `client-stream/start` source object

Announces the active input stream format and provides any required codec header data.

The `source` object in [`client-stream/start`](#client--server-client-streamstart) has this structure:

- `source`: object
  - `codec`: 'opus' | 'flac' | 'pcm' - codec to be used
  - `channels`: integer - number of channels, range 1-8; 1 or 2 for `'opus'`
  - `sample_rate`: integer - sample rate to be used
  - `bit_depth`: integer - ignored for `'opus'`
  - `codec_header?`: string - codec header encoded as standard Base64, if necessary (e.g., FLAC)

A `client-stream/start` with a `source` object received while an input stream is already open replaces the stream format in place.

**Channel order:** Channels are ordered as in FLAC ([RFC 9639 section 9.1.3](https://www.rfc-editor.org/rfc/rfc9639#section-9.1.3)) for every codec:

- 1: mono
- 2: left, right
- 3: left, right, center
- 4: front left, front right, back left, back right
- 5: front left, front right, front center, back/surround left, back/surround right
- 6: front left, front right, front center, LFE, back/surround left, back/surround right
- 7: front left, front right, front center, LFE, back center, side left, side right
- 8: front left, front right, front center, LFE, back left, back right, side left, side right

**PCM encoding convention:** For the `'pcm'` codec, samples are encoded as little-endian signed integers (two's complement). 24-bit samples are packed as 3 bytes per sample.

### 客户端 → 服务器：`client-stream/end`

- `'pcm'` - any whole number of PCM frames (one frame = one sample across all channels), interleaved by channel, encoded per the convention above. `codec_header` is absent.
- `'flac'` - one or more complete FLAC frames. `codec_header` is required and carries the `fLaC` stream marker followed by the STREAMINFO metadata block.
- `'opus'` - exactly one Opus packet ([RFC 6716](https://www.rfc-editor.org/rfc/rfc6716)) per chunk, with no container. `codec_header` is absent; the decoder is configured from the announced `sample_rate` and `channels` in `client-stream/start`.

### 客户端 → 服务器：源音频块（二进制）

### <a id="client--server-client-streamend-source"></a><a id="section-15.5"></a>15.5. Client → Server: `client-stream/end` source

A [`client-stream/end`](#client--server-client-streamend) that lists `source` or omits `roles` ends the current input stream. After sending one, the client MUST NOT send another `client-stream/start` with a `source` object until it receives a new server `'start'`. Source audio MUST NOT resume before that `client-stream/start`.

### <a id="client--server-source-audio-chunks-binary"></a><a id="section-15.6"></a>15.6. Client → Server: Source audio chunks (binary)

Receiving a source audio chunk without an open input stream, or while the latest [`client/state`](#client--server-clientstate) received by the server reports `available: false`, is a protocol error: the server MUST close the connection. The client's stream lifecycle messages, audio chunks, and availability updates are delivered in send order on the same connection, so network delay cannot move earlier chunks past `client-stream/end` or an availability update.

Clients MUST send `client-stream/start` before the first audio chunk. Sending `command: 'stop'`, removing the `source` role, or dropping `'playback'` does not itself close an input stream at the server. After any of these, the server MUST tolerate otherwise valid in-flight responses to a previously sent `'start'`, including `client-stream/start` and audio chunks, until it receives `client-stream/end`. It MAY discard audio payloads but MUST process `client-stream/start` and `client-stream/end` in received order.

- Byte 0: message type `12` (uint8)
- Bytes 1-8: timestamp (big-endian int64) - server clock time in microseconds when the first sample was captured
- Rest of bytes: encoded audio

A source audio chunk shorter than 9 bytes is a protocol error: the server MUST close the connection.

在 `client/hello` 消息的 `supported_roles` 中列出 `controller` 角色的每个客户端都必须实现本节中的所有消息。

### 客户端 → 服务端：`client/command` 控制器对象

[`client/command`](#client--server-clientcommand) 中的 `controller` 对象具有以下结构：

## <a id="controller-messages"></a><a id="section-16"></a>16. Controller messages
This section describes messages specific to clients with the `controller` role, which enables the client to control the group this client is part of, and switch between groups.

- `controller`：对象
  - `command`：'play' | 'pause' | 'stop' | 'next' | 'previous' | 'volume' | 'mute' | 'repeat_off' | 'repeat_one' | 'repeat_all' | 'shuffle' | 'unshuffle' | 'switch' | 'seek' | 'seek_relative' - 必须是客户端在 [`server/state`](#server--client-serverstate-controller-object) 中接收到的最新控制器状态的 `supported_commands` 中列出的值之一。服务端必须忽略其当前 `supported_commands` 中不存在的命令
  - `volume?`：整数 - 音量范围 0-100，仅当 `command` 为 `volume` 时设置
  - `mute?`：布尔值 - true 表示静音，false 表示取消静音，仅当 `command` 为 `mute` 时设置
  - `position_ms?`：整数 - 绝对播放位置，以毫秒为单位，范围为 0 到 [`seek_max_ms`](#server--client-serverstate-controller-object)，仅当 `command` 为 `seek` 时设置
  - `offset_ms?`：整数 - 相对于当前位置的有符号偏移量，以毫秒为单位（正数向前，负数向后），仅当 `command` 为 `seek_relative` 时设置

### <a id="client--server-clientcommand-controller-object"></a><a id="section-16.1"></a>16.1. Client → Server: `client/command` controller object

**设置组音量：** 通过 'volume' 命令设置组音量时，服务端必须对组中支持 `volume` 命令的播放器应用以下算法，在尽可能接近请求音量的同时保留相对音量级别（受播放器边界限制）。不支持音量的播放器将被排除，且不接收音量命令：

The `controller` object in [`client/command`](#client--server-clientcommand) has this structure:

- `controller`: object
  - `command`: 'play' | 'pause' | 'stop' | 'next' | 'previous' | 'volume' | 'mute' | 'repeat_off' | 'repeat_one' | 'repeat_all' | 'shuffle' | 'unshuffle' | 'switch' | 'seek' | 'seek_relative' - MUST be one of the values listed in `supported_commands` from the latest controller state the client received in [`server/state`](#server--client-serverstate-controller-object). The server MUST ignore commands absent from its current `supported_commands`
  - `volume?`: integer - volume range 0-100, required if `command` is `'volume'`, absent otherwise
  - `mute?`: boolean - true to mute, false to unmute, required if `command` is `'mute'`, absent otherwise
  - `position_ms?`: integer - absolute playback position in milliseconds, range 0 to [`seek_max_ms`](#server--client-serverstate-controller-object), required if `command` is `'seek'`, absent otherwise
  - `offset_ms?`: integer - signed offset in milliseconds from the current position (positive forward, negative backward), required if `command` is `'seek_relative'`, absent otherwise

#### <a id="command-behaviour"></a><a id="section-16.1.1"></a>16.1.1. Command behaviour

- `'play'` - resume playback from current position. If nothing is currently playing, the server SHOULD resume the group's last playing media. The server SHOULD retain this history across server and client reboots
- `'pause'` - pause playback at current position
- `'stop'` - stop playback and reset position to beginning
- `'next'` - skip to next track, chapter, etc.
- `'previous'` - skip to previous track, chapter, restart current, etc.
- `'volume'` - set group volume (requires `volume` parameter)
- `'mute'` - set group mute state (requires `mute` parameter)
- `'repeat_off'` - disable repeat mode
- `'repeat_one'` - repeat the current track continuously
- `'repeat_all'` - repeat all tracks continuously
- `'shuffle'` - randomize playback order
- `'unshuffle'` - restore original playback order
- `'switch'` - move this client to the next group in a predefined cycle as described [below](#switch-command-cycle)
- `'seek'` - seek to an absolute position. The client MUST include `position_ms`; the server MUST ignore the command if `position_ms` is outside the range 0 to `seek_max_ms`
- `'seek_relative'` - seek by an offset from the current position. The client MUST include `offset_ms`; the server applies it on a best-effort basis and MUST clamp the result to the seekable range

**Setting group volume:** When setting group volume via the `'volume'` command, the server MUST apply the following algorithm to the players in the group that support the `'volume'` command, preserving relative volume levels while achieving the requested volume as closely as player boundaries allow. Players without volume support are excluded and receive no volume command:

**设置组静音：** 通过 'mute' 命令设置组静音时，服务端会将静音状态应用于组中支持 `mute` 命令的每个播放器。组音量更改不会影响任何播放器的 `muted` 状态（请参阅[播放器角色](#player-messages)）。

#### 切换命令循环

**上一组优先级：** 如果客户端仍在变为不可用（`available: false`）或发送 [`client/leave`](#client--server-clientleave) 时被移入的单人组中，则 `switch` 命令会优先重新加入上一组。

对于**具有** `player` 角色的客户端，循环包括：
1. 当前正在播放的多客户端组
2. 单客户端组（其他播放器单独播放）
3. 仅包含此客户端的单人组

**Setting group mute:** When setting group mute via the `'mute'` command, the server applies the mute state to each player in the group that supports the `'mute'` command. Group volume changes do not affect any player's `muted` state (see the [`player` role](#player-messages)).

#### <a id="switch-command-cycle"></a><a id="section-16.1.2"></a>16.1.2. Switch command cycle

**Previous group priority:** If the client is still in the solo group it was moved to on becoming unavailable (`available: false`) or on sending [`client/leave`](#client--server-clientleave), the `'switch'` command prioritizes rejoining the previous group.

- `controller`：对象
  - `supported_commands`：字符串数组 - 以下项的子集：'play' | 'pause' | 'stop' | 'next' | 'previous' | 'volume' | 'mute' | 'repeat_off' | 'repeat_one' | 'repeat_all' | 'shuffle' | 'unshuffle' | 'switch' | 'seek' | 'seek_relative'
  - `volume`：整数 - 整个组的音量，范围 0-100
  - `muted`：布尔值 - 整个组的静音状态
  - `repeat`：'off' | 'one' | 'all' - 重复模式：'off' = 不重复，'one' = 重复当前曲目，'all' = 重复所有曲目（在队列、播放列表等中）
  - `shuffle`：布尔值 - 随机播放模式已启用/禁用
  - `seek_max_ms?`：整数 - 'seek' 可以定位的最大绝对位置，以毫秒为单位（例如，当前曲目的结尾）。当 'seek' 在 `supported_commands` 中时，服务端必须包含此项；当可跳转范围未知时（例如，直播流），服务端必须省略 'seek'；仍然可以提供 'seek_relative'

**读取组音量：** 报告的组音量是组中支持 `volume` 命令的播放器音量的平均值，四舍五入为整数。不支持音量的播放器将从计算中排除。如果组中没有播放器支持 `volume`，则组音量报告为 100，并且 `'volume'` 将从控制器 `supported_commands` 中移除。播放器可能会在会话中途更改其 [`supported_commands`](#client--server-clientstate-player-object)，因此每当播放器的音量支持发生变化时，服务端都会重新计算组音量和控制器 `supported_commands`。

### <a id="server--client-serverstate-controller-object"></a><a id="section-16.2"></a>16.2. Server → Client: `server/state` controller object

### 服务器 → 客户端：`server/state` 元数据对象

- `controller`: object
  - `supported_commands`: string[] - subset of: `'play'` | `'pause'` | `'stop'` | `'next'` | `'previous'` | `'volume'` | `'mute'` | `'repeat_off'` | `'repeat_one'` | `'repeat_all'` | `'shuffle'` | `'unshuffle'` | `'switch'` | `'seek'` | `'seek_relative'`. Clients MUST ignore entries they do not recognize
  - `volume`: integer - volume of the whole group, range 0-100
  - `muted`: boolean - mute state of the whole group
  - `repeat`: 'off' | 'one' | 'all' - repeat mode: `'off'` = no repeat, `'one'` = repeat current track, `'all'` = repeat all tracks (in the queue, playlist, etc.)
  - `shuffle`: boolean - shuffle mode enabled/disabled
  - `seek_max_ms?`: integer - maximum absolute position in milliseconds a `'seek'` may target (e.g., the end of the current track), required if `'seek'` is in `supported_commands`. The server MUST omit `'seek'` when the seekable range is unknown (e.g., live streams); `'seek_relative'` MAY still be offered

**Reading group volume:** Reported group volume is the average of the volumes of players in the group that support the `'volume'` command, rounded to an integer. Players without volume support are excluded from the calculation. If no player in the group supports `'volume'`, group volume is reported as 100 and `'volume'` is dropped from the controller `supported_commands`. A player MAY change its [`supported_commands`](#client--server-clientstate-player-object) mid-session, so the server recomputes both the group volume and the controller `supported_commands` whenever a player's volume support changes.

**Reading group mute:** Group mute is `true` only when all mute-supporting players in the group are muted. Players without mute support are excluded. If some supporting players are muted and others are not, group mute is `false`. If no player in the group supports `'mute'`, group mute is reported as `false` and `'mute'` is dropped from the controller `supported_commands`. The server recomputes group mute and the controller `supported_commands` the same way when a player's mute support changes.

## <a id="metadata-messages"></a><a id="section-17"></a>17. Metadata messages
This section describes messages specific to clients with the `metadata` role, which handle display of track information and playback progress. Metadata clients receive state updates with track details.

### <a id="server--client-serverstate-metadata-object"></a><a id="section-17.1"></a>17.1. Server → Client: `server/state` metadata object

##### 计划元数据的服务器规则

- `metadata`: object
  - `timestamp`: integer - server clock time in microseconds at which this metadata takes effect, and the point [progress extrapolation](#calculating-current-track-position) runs from. A past or present timestamp describes the currently playing audio; a future timestamp schedules the update (see [Scheduled metadata updates](#scheduled-metadata-updates))
  - `title?`: string - track title. MUST be at most 255 bytes in UTF-8
  - `artist?`: string - primary artist(s). MUST be at most 255 bytes in UTF-8
  - `album_artist?`: string - album artist(s). MUST be at most 255 bytes in UTF-8
  - `album?`: string - name of the album or release that this track belongs to. MUST be at most 255 bytes in UTF-8
  - `artwork_url?`: string - URL to artwork image. Useful for clients that want to forward metadata to external systems or for powerful clients that can fetch and process images themselves. MUST be at most 2048 bytes in UTF-8
  - `year?`: integer - release year (e.g., 2024)
  - `track?`: integer - track number on the album, at least 1, absent when unknown or not applicable
  - `progress?`: object - playback progress information. Omitting it clears the client's position, so include it in every `metadata` state that has a position to report. The server MUST send a new `metadata` state whenever playback state changes (play, pause, resume, seek, playback speed change), unless the change was already conveyed by a scheduled update
    - `track_progress`: integer - playback position in milliseconds since start of track, measured at `timestamp`
    - `track_duration`: integer - total track length in milliseconds, 0 for unlimited/unknown duration (e.g., live radio streams)
    - `playback_speed`: integer - playback speed multiplier * 1000 (e.g., 1000 = normal speed, 1500 = 1.5x speed, 500 = 0.5x speed, 0 = paused)

`title`, `artist`, `album_artist`, and `album` are [plain text](#definitions).

#### <a id="scheduled-metadata-updates"></a><a id="section-17.1.1"></a>17.1.1. Scheduled metadata updates

#### 计算当前曲目位置

Clients keep a **current state** plus at most one **pending update**. The current state is the most recently applied `metadata` object and is what the client displays. A message whose `timestamp`, translated to the local clock via the [time filter](#clock-synchronization) (current best estimate, no waiting for convergence), is still in the future becomes the pending update, replacing any held one, and is applied when that moment is reached. A message whose translated timestamp is in the past or present is applied immediately and discards any held pending update. Clients MAY show the pending update early (e.g., a coming-up display for the next track).

##### <a id="server-rules-for-scheduled-metadata"></a><a id="section-17.1.1.1"></a>17.1.1.1. Server rules for scheduled metadata

Servers SHOULD NOT send a scheduled update more than 20 seconds before its `timestamp`.

To cancel a scheduled update, resend the current state with a past or present `timestamp`. A new future-timestamped message replaces the scheduled update rather than queueing behind it; to show two updates in sequence, send the second only after the first's timestamp has passed on the server's clock.

#### <a id="calculating-current-track-position"></a><a id="section-17.1.2"></a>17.1.2. Calculating current track position

Clients can calculate the current track position at any time using the `timestamp` and `progress` values from the current metadata state, never from a pending scheduled update (see [Scheduled metadata updates](#scheduled-metadata-updates)):

```python
calculated_progress = metadata.progress.track_progress + (current_time - metadata.timestamp) * metadata.progress.playback_speed / 1000000

if metadata.progress.track_duration != 0:
    current_track_progress_ms = max(min(calculated_progress, metadata.progress.track_duration), 0)
else:
    current_track_progress_ms = max(calculated_progress, 0)
```

通过反转[时间过滤器](#clock-synchronization)的服务器到本地映射，获取以服务器时钟微秒为单位的 `current_time`。
## 封面艺术消息
本节描述特定于具有 `artwork` 角色的客户端的消息，这些客户端负责处理封面艺术图像的显示。封面艺术客户端以其首选的格式和分辨率接收图像。

## <a id="artwork-messages"></a><a id="section-18"></a>18. Artwork messages
This section describes messages specific to clients with the `artwork` role, which handle display of artwork images. Artwork clients receive images in their preferred format and resolution.

### 客户端 → 服务器：`client/state` artwork 对象

### <a id="client--server-clientstate-artwork-object"></a><a id="section-18.1"></a>18.1. Client → Server: `client/state` artwork object

The `artwork` object in [`client/state`](#client--server-clientstate) has this structure:

- `artwork`: object
  - `channels`: object[] - configuration the client wants for each artwork channel, array index is the channel number
    - `source`: 'album' | 'artist' | 'none' - artwork source type
    - `format?`: 'jpeg' | 'png' - image format identifier, required if `source` is not `'none'`
    - `width?`: integer - requested width in pixels of the delivered image, required if `source` is not `'none'`
    - `height?`: integer - requested height in pixels of the delivered image, required if `source` is not `'none'`

The `channels` array is positional from channel 0 (length 1-4). A channel index the array does not cover is `source: 'none'`, so a client MAY truncate the array after its last active channel, keeping at least one entry.

**注意：** 客户端可以根据其显示能力使用 1-4 个独立的封面艺术通道。通道 0 使用二进制消息类型 8，通道 1 使用类型 9，依此类推。

Servers MUST support `'jpeg'` and `'png'`.

Servers MUST support channels up to 512 pixels in both `width` and `height`. For a channel larger than it supports, the server uses the largest size it supports with the declared aspect ratio, rounded to whole pixels and at least 1 pixel per side.

The server MUST deliver each image at exactly the `width` by `height` its [`stream/start`](#server--client-streamstart) announces for the channel. It MUST scale the source image to fit within those dimensions preserving its aspect ratio, MUST pad the remaining area with black, and MUST NOT crop the image.

When a channel's stream configuration changes while an `artwork` stream is active, the server responds with a [`stream/start`](#server--client-streamstart) carrying the new configuration, followed by immediate artwork updates through binary messages for the channels whose configuration changed and whose new `source` is not `'none'`.

**None source:** If a channel has `source` set to `'none'`, the server will not send any artwork data for that channel. This allows clients to disable and enable specific channels on the fly without needing to re-establish the WebSocket connection (useful for dynamic display layouts).

### <a id="server--client-streamstart-artwork-object"></a><a id="section-18.2"></a>18.2. Server → Client: `stream/start` artwork object

[`stream/start`](#server--client-streamstart) 中的 `artwork` 对象具有以下结构：

- `artwork`: object
  - `channels`: object[] - configuration for each artwork channel, array index is the channel number
    - `source`: 'album' | 'artist' | 'none' - artwork source type
    - `format?`: 'jpeg' | 'png' - format of the encoded image, required if `source` is not `'none'`
    - `width?`: integer - width in pixels of the encoded image, required if `source` is not `'none'`
    - `height?`: integer - height in pixels of the encoded image, required if `source` is not `'none'`

`channels` 数组从通道 0 开始按位置排列，且长度不超过 4。数组未涵盖的通道或 `source` 为 `'none'` 的通道不会被流式传输；服务器应当（SHOULD）在最后一个流式传输的通道之后截断该数组。

Each channel's configuration MUST match the channel's current [`client/state`](#client--server-clientstate-artwork-object) artwork declaration, a channel the state array does not cover counting as `source: 'none'`. For a channel larger than the server supports, `width` and `height` are instead the smaller size the server uses.

**延迟加入：** 在封面艺术 `stream/start`（初始或重连后）之后，服务器应当（SHOULD）迅速为每个 `source` 不是 `'none'` 的通道发送当前图像，以便在曲目中途加入的客户端不会在下一首曲目更改前保持空白。如果该通道还提前安排了图像，服务器会先发送当前图像，然后重新发送已安排的图像（如果顺序相反，当前图像会丢弃该安排）。

### <a id="server--client-artwork-binary"></a><a id="section-18.3"></a>18.3. Server → Client: Artwork (binary)

服务器不得（MUST NOT）在活动封面艺术流之外发送封面艺术消息。

在活动流期间，不可用的客户端应当（SHOULD）丢弃其他方面有效的图像数据，并且不得（MUST NOT）仅因其到达而关闭连接。

在活动流期间，丢弃图像数据的客户端必须（MUST）仍然处理 announce 和 cancel，并将每个部分的 `data` 字节计入 `total_size`。

图像通过一个 announce 后跟编码图像的部分进行传输，所有操作均在其通道上进行。announce 携带图像的总大小，不包含图像数据。

**线路格式：**

- Announce: `[type][flags][timestamp][total_size]`
- Part: `[type][flags][data]`
- Cancel: `[type][flags]`

**Fields:**

- `type` (byte 0): uint8, range 8-11 - corresponds to artwork channel 0-3 respectively
- `flags` (byte 1): uint8 - bit 0 is set on a cancel message (defined below) and bit 1 on an announce message; a part sets neither. Bits 2-7 are reserved and MUST be zero
- `timestamp` (announce, bytes 2-9): big-endian int64 - server clock time in microseconds when the image should be displayed by the device
- `total_size` (announce, bytes 10-13): big-endian uint32 - size in bytes of the encoded image
- `data` (part, rest of bytes): the next bytes of the encoded image

所有部分拼接后的 `data` 即为编码图像；当接收到的数据达到 `total_size` 时，传输完成。带有 `total_size` 为 `0` 的 announce 会立即完成，没有 part。封面艺术消息不得（MUST NOT）超过 65519 字节，以便它可以在单个 Noise 传输消息中容纳而无需[分片](#fragmentation)。

A client MAY discard an image whose `total_size` exceeds a limit it chooses. The limit SHOULD be large enough that no valid image it can receive exceeds it.

At most one image transfer is in flight at a time across all of the role's channels: a transfer is in flight from its announce until it completes or its partly received image is discarded. The server MUST NOT announce an image, on any channel, while a transfer is in flight; to replace an image still in flight, it cancels that transfer first. The server MUST cancel an in-flight transfer before sending an artwork [`stream/end`](#server--client-streamend) or a [`stream/start`](#server--client-streamstart) that changes that transfer's channel configuration. Any other messages MAY be sent between the messages of a transfer.

服务器应当（SHOULD）对传输的部分进行节奏控制（分批发送），而不是背靠背地连续发送。封面艺术不是时间关键型的，因此分散发送部分可以防止大图像延迟连接承载的其他角色，例如 `player@v1` 音频块。

The timestamp indicates when this artwork should be displayed. Per channel, clients keep the **current image**, which is always what the channel shows, plus at most one **pending image**: the most recently announced image, from its announce until it becomes current. An announce discards that channel's pending image. The pending image becomes current once its transfer is complete and its timestamp, translated to the local clock via the [time filter](#clock-synchronization) (current best estimate, no waiting for convergence), has been reached; artwork is never dropped for lateness. Clients MAY ease into a complete pending image around its timestamp (e.g., a cross-fade) or show it early (e.g., a coming-up display). On [`stream/end`](#server--client-streamend) for the `artwork` role, clients MUST clear the current image and discard any pending image, so the channel no longer displays artwork. A [`stream/start`](#server--client-streamstart) that changes a channel's configuration likewise discards that channel's pending image, and the server re-sends the image if it still applies.

**清除封面艺术：** 要清除特定通道上当前显示的封面艺术，服务器为该通道发送一个空图像：一个 `total_size` 为 `0` 的 announce。空图像遵循与任何其他图像相同的规则：未来的时间戳会安排清除操作。在 [`stream/start`](#server--client-streamstart) 将通道的 `source` 设置为 `'none'` 之前，服务器必须（MUST）使用过去或现在的时间戳通过这种方式清除该通道。

**Cancel 消息：** 仅由 `type` 和 `flags` 字节组成的消息，其中设置了位 0。它会丢弃该通道的待定图像，立即生效；当前图像不受影响。

**格式错误的消息**属于协议错误：客户端必须（MUST）关闭连接。这些情况包括：消息短于 2 字节或超过上述大小上限、长度不是 14 字节的 announce、长于 2 字节的 cancel 消息、非零的保留标志位，以及同时设置了位 0 和位 1 的消息。

**活动封面艺术流内的格式错误序列**也要求客户端关闭连接：在传输进行中时收到 announce、在没有传输进行中或在非进行中传输的通道上收到 part，以及其 `data` 会超出 `total_size` 的 part。

#### <a id="server-rules-for-scheduled-artwork"></a><a id="section-18.3.1"></a>18.3.1. Server rules for scheduled artwork

服务器不应当（SHOULD NOT）在其时间戳前超过 20 秒发送计划的图像 announce 消息。

要取消计划的图像，请发送 cancel 消息。新的带有未来时间戳的图像会替换计划的图像，而不是在其后排队；要按顺序显示两个图像，只有在第一个图像的时间戳在服务器时钟上过去后才发送第二个。
## Visualizer 消息
本节描述具有 `visualizer` 角色的客户端专用的消息，这些客户端为正在播放的音频创建可视化呈现。Visualizer 客户端接收根据组内当前播放音频计算出的音频分析数据。

## <a id="visualizer-messages"></a><a id="section-19"></a>19. Visualizer messages
This section describes messages specific to clients with the `visualizer` role, which create visual representations of the audio being played. Visualizer clients receive audio analysis data computed from the audio currently playing in the group, without any player's volume or mute applied.

Each visualizer binary message carries exactly one frame. The server emits messages in non-decreasing timestamp order so clients can process them in arrival order. Types the server cannot stream are silently omitted from the set echoed in [`stream/start`](#server--client-streamstart-visualizer-object). `'beat'` and `'peak'` are event-driven; all other types are periodic. `rate_max` applies only to periodic types.

**`beat` 与 `peak` 的区别：** `beat` 是由节拍/节奏追踪推导出的音乐脉冲，落在节奏网格上，强拍（downbeat）标记小节的开始。精确的节拍检测通常依赖离线分析（例如神经节拍追踪器），不具备这种分析能力的服务器会省略该类型。`peak` 是从音频流实时检测到的能量突变，在任何瞬态（鼓点、镲片、起音）上触发，与节奏网格无关。`beat` 和 `peak` 可以在同一次敲击上触发，`peak` 也可能在没有任何 `beat` 的小节中间触发。

**`'beat'` vs `'peak'`:** `'beat'` is a musical pulse derived from tempo/beat tracking, landing on the rhythmic grid with downbeats marking bar starts. Accurate beat detection often relies on offline analysis (e.g., neural beat trackers); servers without such analysis omit the type. `'peak'` is an energy onset detected live from the audio stream and fires on any transient (drum hits, cymbal crashes, attacks), independent of the rhythmic grid. A `'beat'` and a `'peak'` can fire on the same hit, or a `'peak'` can fire mid-bar with no `'beat'`.

### <a id="client--server-clienthello-visualizerv1-support-object"></a><a id="section-19.1"></a>19.1. Client → Server: `client/hello` visualizer@v1 support object

The `visualizer@v1_support` object in [`client/hello`](#client--server-clienthello) has this structure:

- `visualizer@v1_support`: object
  - `buffer_capacity`: integer - 缓冲的 visualizer 二进制消息的最大总字节数，只统计每条重组后消息的类型字节、时间戳和数据

The server MUST NOT send a message if its size plus the total size of previously sent visualizer messages with future timestamps on the server's clock would exceed `buffer_capacity`. Sending a visualizer `stream/clear` without `from_timestamp` or a `stream/end` resets this count. A `stream/clear` with `from_timestamp` removes only the messages it discards. An in-place `stream/start` does not.

请求的数据类型、帧率上限和频谱配置是动态的，通过 [`client/state`](#client--server-clientstate-visualizer-object) 的 visualizer 对象上报。

### <a id="client--server-clientstate-visualizer-object"></a><a id="section-19.2"></a>19.2. Client → Server: `client/state` visualizer object

[`client/state`](#client--server-clientstate) 中的 `visualizer` 对象结构如下：

- `visualizer`: object
  - `types`: string[] - visualization data types requested by the client: `'beat'`, `'loudness'`, `'f_peak'`, `'peak'`, `'spectrum'`. MAY be empty to request no visualization data. Servers MUST ignore types they do not recognize
  - `rate_max`: integer - maximum periodic visualization frames per second per type (applies independently to `'loudness'`, `'f_peak'`, `'spectrum'`), greater than 0. Does not apply to `'beat'` or `'peak'` events
  - `spectrum?`: object - spectrum configuration, required if `types` includes `'spectrum'`
    - `n_disp_bins`: integer - number of display bins (i.e., bars on a graphical equalizer), at least 1
    - `scale`: 'mel' | 'log' | 'lin' - mapping from FFT frequencies to display bins. `'mel'` uses the HTK mel formula (`m = 2595 * log10(1 + f/700)`), `'log'` uses base-10 logarithm of frequency, `'lin'` uses linear frequency spacing
    - `f_min`: integer - lowest frequency in Hz to bin, non-negative
    - `f_max`: integer - highest frequency in Hz to bin

当 `visualizer` 流处于活动状态时此配置发生变化，服务器会重新推导流配置，如有变化则发送 [`stream/start`](#server--client-streamstart)；如果没有活动流，配置将应用于服务器启动的下一个流。

A `visualizer` object whose `types` include `'spectrum'` without a `spectrum` object is a protocol error: the server MUST close the connection. So is a `spectrum` object with `f_min` at or above `f_max`.

### <a id="server--client-streamstart-visualizer-object"></a><a id="section-19.3"></a>19.3. Server → Client: `stream/start` visualizer object

[`stream/start`](#server--client-streamstart) 中的 `visualizer` 对象结构如下：

- `visualizer`: object
  - `types`: string[] - visualization data types the server will stream. MUST be a subset of the types the client requested in its current [`client/state`](#client--server-clientstate-visualizer-object)
  - `rate_max`: integer - periodic frames per second per type the server will emit. MUST NOT exceed the client's requested `rate_max`
  - `tracks_downbeats?`: boolean - required if `types` includes `'beat'`, absent otherwise. True if the server's beat tracker also identifies bar starts (downbeats). When false, the downbeat flag on `'beat'` messages is always 0
  - `spectrum?`: object - spectrum configuration, only if `types` includes `'spectrum'`. MUST match the client's current requested configuration
    - `n_disp_bins`: integer - number of display bins
    - `scale`: 'mel' | 'log' | 'lin' - mapping from FFT frequencies to display bins
    - `f_min`: integer - lowest frequency in Hz
    - `f_max`: integer - highest frequency in Hz

When the `visualizer` object updates an active stream, frames sent before this message use the previous configuration and frames sent after it use the new configuration. Clients MUST keep buffered frames and interpret each frame under the configuration in effect when it was received.

### <a id="server--client-streamclear-visualizer"></a><a id="section-19.4"></a>19.4. Server → Client: `stream/clear` visualizer

When [`stream/clear`](#server--client-streamclear) includes the `visualizer` role, clients MUST clear all buffered visualization data and continue with data received after this message.

When the message carries `from_timestamp`, clients MUST instead discard only the buffered messages whose timestamp is at or after `from_timestamp`, keep the earlier ones, and continue with data received after this message. Discarded messages count as never sent. Until the next `stream/clear`, messages sent after it MUST NOT have a timestamp earlier than `from_timestamp`.

### <a id="server--client-visualization-data-binary"></a><a id="section-19.5"></a>19.5. Server → Client: Visualization data (binary)

Servers MUST NOT send visualization messages outside an active visualizer stream. While the group's [`playback_state`](#server--client-groupupdate) is `'stopped'`, the server MUST NOT send visualization messages.

在活动流期间，不可用的客户端应当丢弃本来有效的可视化数据，并且不得仅因其到达而关闭连接。

每种可视化 `type` 都有自己的二进制消息类型。每条消息恰好携带一帧 `[timestamp:8][data]`：

- Byte 0: message type (uint8, one of the types listed below)
- Bytes 1-8: timestamp (big-endian int64) - server clock time in microseconds when this data should be displayed, which is when the audio it describes plays. A value computed over a window of audio describes the middle of that window. Clients MUST translate this server timestamp to their local clock using the [time filter](#clock-synchronization)
- Rest of bytes: data, layout per type below; all `uint16` fields are big-endian

A visualization message shorter than 9 bytes is a protocol error: the client MUST close the connection.

到达时时间戳已成过去的数据会被丢弃；过期的可视化帧永远不会被渲染。

`'loudness'`, `'spectrum'` bins, and the `'f_peak'` amplitude use the full `uint16` range 0-65535, where 0 = silence and 65535 = full scale. Values are dB-scaled: -60 dB → 0, 0 dB → 65535, mapped linearly across that range, and levels outside it are clamped. 0 dB is the RMS level of a full-scale square wave, so a full-scale 1 kHz sine wave has a `'loudness'` of about -3 dB. `'loudness'` uses only the K-weighting filter and the -0.691 dB offset of ITU-R BS.1770, and `'f_peak'` is A-weighted as defined in IEC 61672-1. `'spectrum'` bins are not weighted.

Servers MUST average the power of the audio channels rather than their samples. Servers SHOULD NOT smooth a value with the values of other windows of audio.

消息类型 `21`、`22` 和 `23` 在该角色 16-23 的分配中保留给未来的 visualizer 类型，实现不得使用。

#### <a id="loudness--message-type-16"></a><a id="section-19.5.1"></a>19.5.1. `loudness` — message type `16`

- 2 字节：`uint16` 值

Overall K-weighted loudness in dB (see scaling above). Servers SHOULD measure it over about 40 ms of audio, or over `1 / rate_max` seconds when that is longer, with `rate_max` from [`stream/start`](#server--client-streamstart-visualizer-object).

#### <a id="beat--message-type-17"></a><a id="section-19.5.2"></a>19.5.2. `beat` — message type `17`

- 1 字节：`uint8` 标志位。位 0 = 强拍（小节起始）。位 1-7 保留，服务器必须置零，客户端忽略

音乐节拍事件。只有当 [`stream/start`](#server--client-streamstart-visualizer-object) 设置 `tracks_downbeats: true` 时位 0 才有意义；否则它始终为 0。

#### <a id="f_peak--message-type-18"></a><a id="section-19.5.3"></a>19.5.3. `f_peak` — message type `18`

- 2 字节：`uint16` freq - 主导频率（Hz）（0 = 未检测到峰值，此时 amp 也必须为 0）
- 2 字节：`uint16` amp - 幅度（换算见上文）

Tracks the dominant FFT bin after A-weighting, which is not always the fundamental: strong harmonics can dominate, so do not treat `'f_peak'` as the musical note being played. A-weighting lowers bass, so `'f_peak'` favors mid-range frequencies over bass with more energy. Servers SHOULD compute `'f_peak'` over about 40 ms of audio.

#### <a id="spectrum--message-type-19"></a><a id="section-19.5.4"></a>19.5.4. `spectrum` — message type `19`

- 2*n 字节：`uint16[n]` 频段，从低频到高频。`n` = [`stream/start`](#server--client-streamstart-visualizer-object) 中的 `n_disp_bins`

Magnitude per display bin (see scaling above). Servers MAY impose an implementation-defined upper bound of at least 256 on `n_disp_bins` to keep per-frame size sensible. When the requested `n_disp_bins` exceeds the bound, the server leaves `'spectrum'` out of `types` in [`stream/start`](#server--client-streamstart-visualizer-object).

Bin edge `i`, for `i` from 0 to `n_disp_bins`, is the frequency `f` where `s(f) = s(f_min) + i * (s(f_max) - s(f_min)) / n_disp_bins`, with `s` the `scale` mapping from [`client/state`](#client--server-clientstate-visualizer-object). For `'log'`, an `f_min` below 1 Hz counts as 1 Hz. Display bin `i` covers frequencies from edge `i` up to, but not including, edge `i + 1`. A bin entirely above half the sample rate the server analyzes at reads 0.

Servers SHOULD compute the bins over about 40 ms of audio. Each bin MUST sum the power in its range rather than average it. An FFT bin spans half the FFT bin spacing on either side of its frequency. Servers SHOULD split the power of each FFT bin between the display bins it overlaps, in proportion to the overlap in Hz.

#### <a id="peak--message-type-20"></a><a id="section-19.5.5"></a>19.5.5. `peak` — message type `20`

- 1 字节：`uint8` strength

能量突变事件。在任何瞬态（鼓点、镲片、起音）上触发，与音乐节拍无关。`strength` 取值 0-255，供客户端缩放闪烁强度。
## 颜色消息
本节描述具有 `color` 角色的客户端特有的消息，这些客户端接收从当前音频派生的颜色。颜色可以从专辑封面中提取、由音乐源提供，或由服务器手动编程。

Servers SHOULD check for an onset at least every 20 ms, as follows:

1. Measure the energy of about 40 ms of audio, without weighting.
2. Take the rise: how far that energy is above its average over about the preceding 300 ms, in dB.
3. Send a `'peak'` when the rise passes about 2 dB, but not within about 80 ms of the previous `'peak'`.
4. Set `strength` from the ratio of that energy to its average: 1 at a ratio of about 1.6 (about 2 dB), growing linearly with the ratio to 255 at about 7.6 (about 9 dB).

## <a id="color-messages"></a><a id="section-20"></a>20. Color messages
This section describes messages specific to clients with the `color` role, which receive colors derived from the current audio. Colors may be extracted from album artwork, provided by the music source, or manually programmed by the server.

### <a id="server--client-serverstate-color-object"></a><a id="section-20.1"></a>20.1. Server → Client: `server/state` color object

- `color`：对象
  - `timestamp`：整数 - 这些颜色生效的服务器时钟时间（以微秒为单位）。过去或现在的时间戳描述当前正在播放的音频；未来的时间戳安排更新（请参阅[计划颜色更新](#scheduled-color-updates)）
  - `background_dark?`：整数数组 - 适合深色模式的背景颜色，格式为 `[R, G, B]`，值范围为 0-255。服务器必须确保与白色文本以及 `on_dark`（如果也存在）的最小 WCAG 对比度为 4.5:1。
  - `background_light?`：整数数组 - 适合浅色模式的背景颜色，格式为 `[R, G, B]`，值范围为 0-255。服务器必须确保与黑色文本以及 `on_light`（如果也存在）的最小 WCAG 对比度为 4.5:1。
  - `primary?`：整数数组 - 主色调，格式为 `[R, G, B]`，值范围为 0-255。未针对对比度进行调整。
  - `accent?`：整数数组 - 辅助色或互补色，格式为 `[R, G, B]`，值范围为 0-255。未针对对比度进行调整。
  - `on_dark?`：整数数组 - 适合在深色背景上使用的浅色，格式为 `[R, G, B]`，值范围为 0-255。服务器必须确保与 `background_dark`（如果也存在）以及黑色文本的最小 WCAG 对比度为 4.5:1，因此它也可以作为备用的浅色背景。
  - `on_light?`：整数数组 - 适合在浅色背景上使用的深色，格式为 `[R, G, B]`，值范围为 0-255。服务器必须确保与 `background_light`（如果也存在）以及白色文本的最小 WCAG 对比度为 4.5:1，因此它也可以作为备用的深色背景。

- `color`: object
  - `timestamp`: integer - server clock time in microseconds at which these colors take effect. A past or present timestamp describes the currently playing audio; a future timestamp schedules the update (see [Scheduled color updates](#scheduled-color-updates))
  - `background_dark?`: integer[] - background color suitable for dark mode as `[R, G, B]` with values in the range 0-255. The server MUST ensure a minimum WCAG contrast ratio of 4.5:1 with white text and with `on_dark` (if also present)
  - `background_light?`: integer[] - background color suitable for light mode as `[R, G, B]` with values in the range 0-255. The server MUST ensure a minimum WCAG contrast ratio of 4.5:1 with black text and with `on_light` (if also present)
  - `primary?`: integer[] - the dominant color, as `[R, G, B]` with values in the range 0-255. Not adjusted for contrast
  - `accent?`: integer[] - a secondary or complementary color, as `[R, G, B]` with values in the range 0-255. Not adjusted for contrast
  - `on_dark?`: integer[] - a light color suitable for use on dark backgrounds, as `[R, G, B]` with values in the range 0-255. The server MUST ensure a minimum WCAG contrast ratio of 4.5:1 with `background_dark` (if also present) and with black text, so it can also serve as an alternative light background
  - `on_light?`: integer[] - a dark color suitable for use on light backgrounds, as `[R, G, B]` with values in the range 0-255. The server MUST ensure a minimum WCAG contrast ratio of 4.5:1 with `background_light` (if also present) and with white text, so it can also serve as an alternative dark background

#### <a id="scheduled-color-updates"></a><a id="section-20.1.1"></a>20.1.1. Scheduled color updates

客户端保留一个**当前状态**以及最多一个**待处理更新**。当前状态是最近应用的 `color` 对象，也是客户端渲染的依据。如果消息的 `timestamp` 通过[时间过滤器](#clock-synchronization)（当前最佳估计，无需等待收敛）转换到本地时钟后仍处于未来，则该消息将成为待处理更新，替换任何已保留的更新，并在到达该时刻时应用。如果转换后的时间戳在过去或现在，则立即应用该消息并丢弃任何已保留的待处理更新。客户端可以在其时间戳附近平滑过渡到待处理更新（例如颜色混合）。

Clients keep a **current state** plus at most one **pending update**. The current state is the most recently applied `color` object and is what the client renders from. A message whose `timestamp`, translated to the local clock via the [time filter](#clock-synchronization) (current best estimate, no waiting for convergence), is still in the future becomes the pending update, replacing any held one, and is applied when that moment is reached. A message whose translated timestamp is in the past or present is applied immediately and discards any held pending update. Clients MAY ease into the pending update around its timestamp (e.g., a color blend).

##### <a id="server-rules-for-scheduled-colors"></a><a id="section-20.1.1.1"></a>20.1.1.1. Server rules for scheduled colors

要取消计划更新，请使用过去或现在的 `timestamp` 重新发送当前状态。新的带有未来时间戳的消息会替换计划更新，而不是在其后排队；要按顺序显示两个更新，只有在第一个时间戳在服务器时钟上过去后才发送第二个。
