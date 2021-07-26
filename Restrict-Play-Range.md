With Media Extended, [Media Fragment URI](./media-fragment-uri) can be used to restrict play range in different types of media, which allows you to create timestamps/media fragments easily. 

- internal link: `[[test.mp4#t=5,10]]`
- internal embeds: `![[test.mp4#t=5,10]]`
- external link: `[5s→10s](http://link/to/test.mp4#t=5,10`
- external embeds: `![](http://link/to/test.mp4#t=5,10`

***

Note:

- In media view, there are several ways to get the current time from media and automatically create timestamps for you. [See here](./get-timestamp) for more details. 
- There are some inline options that can be used to control play behavior. [See here](./inline-options) for more details. 