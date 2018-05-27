Welcome to the god wiki!

### Event List

|Client emit event|<->|Next value of Server 'update' event|
|-:|:-:|:-|
||<<<|sit down|
|sit|>>>||
|start(host)|>>>||
||<<<|check role|
||<<<|night|
||<<<|night-thief|
|thief act|>>>||
||<<<|night-thief-end|
||<<<|night-cupid|
|cupid act|>>>||
||<<<|night-cupid-end|
||<<<|night-cupid-check-role|
||<<<|night-cupid-close-eye|
||<<<|night-couple|
||<<<|night-couple-end|
||<<<|night-guard|
|guard act|>>>||
||<<<|night-guard-end|
||<<<|night-werewolf|
|werewolf act|>>>||
||<<<|night-werewolf-end|
||<<<|night-witch|
|witch act|>>>||
||<<<|night-witch-end|
||<<<|night-seer|
|seer act|>>>||
||<<<|night-seer-end|
||<<<|night-hunter|
||<<<|night-hunter-end|
||<<<|day|
||<<<|day-chief|
|elect chief|>>>||
||<<<|day-chief-speech|
|start chief vote(host)|>>>||
|vote chief|>>>||
||<<<|day-chief-result|
||<<<|day-chief-pk-speech|
||<<<|day-result|
||<<<|day-speech|
|suicide|>>>||
|start vote(host)|>>>||
||<<<|start vote|
|vote|>>>||
||<<<|day-vote-result|
||<<<|day-pk-speech|
|hunter shoot|>>>||
||<<<|hunter-kill|
||<<<|day-last-word|
|end day(host)|>>>||

### Role List
```javascript
[
/* ---------------------------------------- */
  { name: '预言家', value: 'seer' },
  { name: '女巫', value: 'witch' },
  { name: '猎人', value: 'hunter' },
  { name: '白痴', value: 'idiot' },
  { name: '守卫', value: 'guard' },
  { name: '骑士', value: 'knight' },
  { name: '盗贼', value: 'thief' },
  { name: '熊', value: 'bear' },
  { name: '狐狸', value: 'fox' },
  { name: '长老', value: 'elder' },
  { name: '禁言者', value: 'silence' },
  { name: '丘比特', value: 'cupid' },
  { name: '野孩子', value: 'waif' },
  { name: '魔术师', value: 'magician' },
/* ---------------------------------------- */
  { name: '普通村民', value: 'villager' },
/* ---------------------------------------- */
  { name: '狼人', value: 'werewolf' },
/* ---------------------------------------- */
  { name: '白狼王', value: 'white' },
  { name: '狼美人', value: 'beauty' },
  { name: '恶魔', value: 'demon' },
  { name: '魅魔', value: 'succubus' },
  { name: '隐狼', value: 'stealth' }
/* ---------------------------------------- */
]
```