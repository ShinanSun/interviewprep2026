# Design 分类

#### Live Video

A Twitch gamer streaming live. A YouTube creator hosting a live cooking show. A company broadcasting a product launch.

One broadcaster sends video and audio to many viewers.



<table><thead><tr><th>Product or feature</th><th>Main thing sent</th><th width="361.8690185546875">Typical architecture focus</th></tr></thead><tbody><tr><td>Live video, 直播</td><td>Audio and video</td><td>A media server distributes the broadcaster’s stream to many viewers. Bandwidth and video delay matter most.</td></tr><tr><td>Live comments, 直播评论</td><td>Short text comments</td><td>A comment service stores comments, then pushes them to viewers through SSE or similar real-time delivery.</td></tr><tr><td>Chat room, 聊天室</td><td>Two-way text messages</td><td>A messaging service stores and delivers messages between participants. Ordering and missed-message recovery matter.</td></tr><tr><td>Video meeting, Zoom or Meet</td><td>Two-way audio and video</td><td>Media servers route each participant’s audio and video to other participants. It must handle people joining, leaving, speaking, and unstable networks.</td></tr></tbody></table>

A livestream is usually one broadcaster to many viewers. A video meeting is many participants sending media to each other.

<table><thead><tr><th width="118.57464599609375">Type</th><th width="217.0703125">Example</th><th>What happens</th></tr></thead><tbody><tr><td>Live video</td><td>A creator streams a cooking show on YouTube Live</td><td>One broadcaster sends video and audio to many viewers.</td></tr><tr><td>Live comments</td><td>Viewers write “That looks delicious!” beside the cooking stream</td><td>Each comment is saved, then pushed to people watching that same stream.</td></tr><tr><td>Chat room</td><td>A Discord channel for a study group</td><td>Members send text messages to each other and can catch up on messages later.</td></tr><tr><td>Video meeting</td><td>A Zoom team meeting</td><td>Each participant sends and receives live audio and video through media servers.</td></tr></tbody></table>

One way communication use SSE boardcasting events:\
To achieve true real-time comment delivery, we should replace our polling mechanism with Server-Sent Events (SSE). When a viewer joins a live video, they establish a one-way SSE connection to our Comment Management Service. The service maintains this connection and pushes new comments to the client as they arrive.

SSE is perfect for our use case because it's optimized for server-to-client streaming, which matches our comment broadcast pattern. It's more lightweight than WebSockets since we only need one-way communication. It handles reconnection automatically, and it works over standard HTTP, making it easier to implement and maintain. The flow would be: when a new comment is posted, **our service immediately pushes it through the established SSE connections to all viewers of that video**, achieving sub-200 ms latency without the overhead of polling.





<br>
