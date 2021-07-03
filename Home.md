## Classes

<dl>
<dt><a href="#player">player</a></dt>
<dd><p>Player Object</p>
</dd>
</dl>

## Functions

<dl>
<dt><a href="#getNameAtDate">getNameAtDate(player_string, date)</a> ⇒ <code>Promise.&lt;String&gt;</code></dt>
<dd><p>Get the name of the player at a given date.
 Due to API limitations anything before the first name change will be the accounts original name.</p>
</dd>
<dt><a href="#getNameHistory">getNameHistory(player_string)</a> ⇒ <code>Promise.&lt;Object&gt;</code></dt>
<dd><p>Gets Player name History</p>
</dd>
<dt><a href="#getSkin">getSkin(uuid_player)</a> ⇒ <code>Promise.&lt;Object&gt;</code></dt>
<dd><p>Get player skin Url from UUID</p>
</dd>
<dt><a href="#isServerBlocked">isServerBlocked(server)</a> ⇒ <code>Promise.&lt;Boolean&gt;</code></dt>
<dd><p>Checks if a minecraft server url / ip is blocked</p>
</dd>
<dt><a href="#nameToUuid">nameToUuid(player_string)</a> ⇒ <code>Promise.&lt;Object&gt;</code></dt>
<dd><p>Get the UUID from a minecraft player name</p>
</dd>
<dt><a href="#stats">stats()</a> ⇒ <code>Promise.&lt;Object&gt;</code></dt>
<dd><p>Gets stats on minecraft sales</p>
</dd>
<dt><a href="#statusCheck">statusCheck()</a> ⇒ <code>Promise.&lt;Object&gt;</code></dt>
<dd><p>Get Status of Mojang Api</p>
</dd>
<dt><a href="#uuidToName">uuidToName(player_string)</a> ⇒ <code>Promise.&lt;Object&gt;</code></dt>
<dd><p>Get the Player Name from a minecraft player UUID</p>
</dd>
</dl>

<a name="player"></a>

## player
Player Object

**Kind**: global class

* [player](#player)
    * [new player(name_uuid)](#new_player_new)
    * [.uuid](#player+uuid) ⇒ <code>Promise.&lt;string&gt;</code>
    * [.name](#player+name) ⇒ <code>Promise.&lt;string&gt;</code>

<a name="new_player_new"></a>

### new player(name_uuid)

| Param | Description |
| --- | --- |
| name_uuid | A Player Name or Player Uuid |

<a name="player+uuid"></a>

### player.uuid ⇒ <code>Promise.&lt;string&gt;</code>
Get the Uuid for a player

**Kind**: instance property of [<code>player</code>](#player)
<a name="player+name"></a>

### player.name ⇒ <code>Promise.&lt;string&gt;</code>
Get the Name for a Player

**Kind**: instance property of [<code>player</code>](#player)
<a name="getNameAtDate"></a>

## getNameAtDate(player_string, date) ⇒ <code>Promise.&lt;String&gt;</code>
 Due to API limitations anything before the first name change will be the accounts original name.

**Kind**: global function
**Returns**: <code>Promise.&lt;String&gt;</code> - The name in plain Text

| Param | Type | Description |
| --- | --- | --- |
| player_string | <code>Object</code> | Player Object or a Uuid as a string |
| date | <code>Date</code> | The Date to get the name at |

<a name="getNameHistory"></a>

## getNameHistory(player_string) ⇒ <code>Promise.&lt;Object&gt;</code>
Gets Player name History

**Kind**: global function
**Returns**: <code>Promise.&lt;Object&gt;</code> - An Object containing names and the date they were set

| Param | Type | Description |
| --- | --- | --- |
| player_string | <code>Object</code> | Player Object or a Uuid as a string |

<a name="getSkin"></a>

## getSkin(uuid_player) ⇒ <code>Promise.&lt;Object&gt;</code>
Get player skin Url from UUID

**Kind**: global function
**Returns**: <code>Promise.&lt;Object&gt;</code> - {skin, cape}

| Param | Type | Description |
| --- | --- | --- |
| uuid_player | <code>Object</code> | Player Object or a Uuid as a string |

<a name="isServerBlocked"></a>

## isServerBlocked(server) ⇒ <code>Promise.&lt;Boolean&gt;</code>
Checks if a minecraft server url / ip is blocked

**Kind**: global function
**Returns**: <code>Promise.&lt;Boolean&gt;</code> - True / False

| Param | Type | Description |
| --- | --- | --- |
| server | <code>String</code> | Server Url / Ip |

<a name="nameToUuid"></a>

## nameToUuid(player_string) ⇒ <code>Promise.&lt;Object&gt;</code>
Get the UUID from a minecraft player name

**Kind**: global function
**Returns**: <code>Promise.&lt;Object&gt;</code> - {name, uuid}

| Param | Type | Description |
| --- | --- | --- |
| player_string | <code>Object</code> | Player Object or a Uuid as a string |

<a name="stats"></a>

## stats() ⇒ <code>Promise.&lt;Object&gt;</code>
Gets stats on minecraft sales

**Kind**: global function
**Returns**: <code>Promise.&lt;Object&gt;</code> - {total, last24h, saleVelocityPerSeconds}
<a name="statusCheck"></a>

## statusCheck() ⇒ <code>Promise.&lt;Object&gt;</code>
Get Status of Mojang Api

**Kind**: global function
<a name="uuidToName"></a>

## uuidToName(player_string) ⇒ <code>Promise.&lt;Object&gt;</code>
Get the Player Name from a minecraft player UUID

**Kind**: global function
**Returns**: <code>Promise.&lt;Object&gt;</code> - {name, uuid}

| Param | Type | Description |
| --- | --- | --- |
| player_string | <code>Object</code> | Player Object or a Uuid as a string |