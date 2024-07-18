uBO blocks some things related to privace/security, but it doesn't aim to be a full replacement of anti-fingerprint tools, most of related issues/discussions/feature requests to implement such functionality have been declined over years, with a headline message: "that it should be handled by separate dedicated tools":
- (08.2015) [Please add option to block sites from tracking battery status](https://github.com/gorhill/uBlock/issues/557)
- (12.2015) [Add plugin fingerprinting protection](https://github.com/gorhill/uBlock/issues/1037)
- (03.2016) [disable canvas fingerprinting in browser and console error in ublock](https://github.com/gorhill/uBlock/issues/1509)
- (05.2016) [Suggestion: Prevent AudioContext fingerprinting](https://github.com/gorhill/uBlock/issues/1647)
- (06.2016) [Suggestion: Canvas Defender](https://github.com/gorhill/uBlock/issues/1696)
- (10.2016) [Canvas - AudioContext - Battery API](https://github.com/gorhill/uBlock/issues/2003)
- (02.2017) [Disable media device fingerprinting](https://github.com/gorhill/uBlock/issues/2378)
- (02.2017) [Leverage Firefox's upcoming All-in-One Fingerprint resistance](https://github.com/gorhill/uBlock/issues/2381)
- (10.2017) [[Feature Request] Random OS Spoofing](https://github.com/gorhill/uBlock/issues/3168)
- (06.2018) [Option to block ETag tracking](https://github.com/uBlockOrigin/uBlock-issues/issues/104)
- (06.2020) [reduce fingerprint produced by uBlock Origin](https://github.com/uBlockOrigin/uBlock-issues/issues/1121)
- (09.2020) [Does uBlock Origin protect against Canvas Fingerprints?](https://github.com/uBlockOrigin/uBlock-issues/issues/1261)
- (12.2020) [Canvas Blocker - Browser Fingerprint Protection](https://github.com/uBlockOrigin/uBlock-issues/issues/1428)
- (05.2021) [More uBlock Options](https://github.com/uBlockOrigin/uBlock-issues/discussions/1752)
- (05.2024) [Allow removing `Accept-CH` response headers](https://github.com/uBlockOrigin/uBlock-issues/issues/3230)

Hence there is no point in spamming the issue tracker by creating new duplicates over and over, discussion and sharing opinions should be continued in already existing threads, new threads will be labeled as `invalid` or `duplicate` and closed.

Though, after this big pile of requests over years, as a rare exception, the following 2 scriptlets have been recently implemented:
- (05.2023) [`spoof-css`](./Resources-Library#spoof-cssjs-) (related discussion: [Scriptlet to spoof CSS property value](https://github.com/uBlockOrigin/uBlock-issues/issues/2618) )
- (09.2023) [`prevent-canvas`](./Resources-Library#prevent-canvasjs-)