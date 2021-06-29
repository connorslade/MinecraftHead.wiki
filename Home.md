## Functions

<dl>
<dt><a href="#nameToUuid">nameToUuid(playerName)</a> ⇒ <code>Promise.&lt;Object&gt;</code></dt>
<dd><p>Get the UUID from a minecraft player name</p>
</dd>
<dt><a href="#uuidToName">uuidToName(uuid)</a> ⇒ <code>Promise.&lt;Object&gt;</code></dt>
<dd><p>Get the Player Name from a minecraft player UUID</p>
</dd>
<dt><a href="#getSkin">getSkin(uuid)</a> ⇒ <code>Promise.&lt;Object&gt;</code></dt>
<dd><p>Get player skin Url from UUID</p>
</dd>
<dt><a href="#statusCheck">statusCheck()</a> ⇒ <code>Promise.&lt;Object&gt;</code></dt>
<dd><p>Get Status of Mojang Api</p>
</dd>
<dt><a href="#isServerBlocked">isServerBlocked(Server)</a> ⇒ <code>Promise.&lt;Boolean&gt;</code></dt>
<dd><p>Checks if a minecraft server url / ip is blocked</p>
</dd>
<dt><a href="#stats">stats()</a> ⇒ <code>Promise.&lt;Object&gt;</code></dt>
<dd><p>Gets stats on minecraft sales</p>
</dd>
</dl>

<a name="nameToUuid"></a>

## nameToUuid(playerName) ⇒ <code>Promise.&lt;Object&gt;</code>
Get the UUID from a minecraft player name

**Kind**: global function
**Returns**: <code>Promise.&lt;Object&gt;</code> - {name, uuid}

| Param | Type |
| --- | --- |
| playerName | <code>String</code> |

<a name="uuidToName"></a>

## uuidToName(uuid) ⇒ <code>Promise.&lt;Object&gt;</code>
Get the Player Name from a minecraft player UUID

**Kind**: global function
**Returns**: <code>Promise.&lt;Object&gt;</code> - {name, uuid}

| Param | Type |
| --- | --- |
| uuid | <code>String</code> |

<a name="getSkin"></a>

## getSkin(uuid) ⇒ <code>Promise.&lt;Object&gt;</code>
Get player skin Url from UUID

**Kind**: global function
**Returns**: <code>Promise.&lt;Object&gt;</code> - {skin, cape}

| Param | Type |
| --- | --- |
| uuid | <code>String</code> |

<a name="statusCheck"></a>

## statusCheck() ⇒ <code>Promise.&lt;Object&gt;</code>
Get Status of Mojang Api

**Kind**: global function
<a name="isServerBlocked"></a>

## isServerBlocked(Server) ⇒ <code>Promise.&lt;Boolean&gt;</code>
Checks if a minecraft server url / ip is blocked

**Kind**: global function
**Returns**: <code>Promise.&lt;Boolean&gt;</code> - True / False

| Param | Type | Description |
| --- | --- | --- |
| Server | <code>String</code> | Url / Ip |

<a name="stats"></a>

## stats() ⇒ <code>Promise.&lt;Object&gt;</code>
Gets stats on minecraft sales

**Kind**: global function
**Returns**: <code>Promise.&lt;Object&gt;</code> - {total, last24h, saleVelocityPerSeconds}