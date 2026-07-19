### Safari
There was support for Safari in the past, several years ago, but not anymore, and it's unknown whether there will be again or not, however there are currently ongoing active main discussions regarding its revival in the coming future:
- [Explanation of the state of uBlock Origin (and other blockers) for Safari](https://github.com/el1t/uBlock-Safari/issues/158)
- [feature: maybe it's time to rethink the possibility of porting to Safari](https://github.com/uBlockOrigin/uBOL-home/issues/52)
- [Safari Version](https://github.com/gorhill/uBlock/issues/1596)

together with a big pile of unnecessary and redundant separate duplicate questions like this:
- [Is there going to be a Safari version coming soon?](https://github.com/uBlockOrigin/uBlock-issues/discussions/3197)

Hence there is no point in spamming the issue tracker by creating new separate duplicates over and over, discussion and sharing opinions should be continued in already existing main threads, new threads will be labeled as `invalid` or `duplicate` and closed.

### Canary

Chrome/Edge Canary are not officially supported, due to too high likelihood of breakage ([example](https://github.com/uBlockOrigin/uBlock-issues/issues/3217#issuecomment-2227376037)). Use either beta or stable.

Also there exists a big pile of invalid issues created over years by Canary users, many of them with an answer: "don't open issues with Canary":
- (01.2016) [gorhill/uBlock/issues/1252#issuecomment-172654184](https://github.com/gorhill/uBlock/issues/1252#issuecomment-172654184)
- (01.2016) [gorhill/uBlock/issues/1253#issuecomment-172651477](https://github.com/gorhill/uBlock/issues/1253#issuecomment-172651477)
- (02.2016) [gorhill/uBlock/issues/1335#issuecomment-178927374](https://github.com/gorhill/uBlock/issues/1335#issuecomment-178927374)
- (04.2017) [gorhill/uBlock/issues/2546#issuecomment-294603426](https://github.com/gorhill/uBlock/issues/2546#issuecomment-294603426)
- (08.2017) [gorhill/uBlock/issues/2896#issuecomment-324897929](https://github.com/gorhill/uBlock/issues/2896#issuecomment-324897929)
- (06.2018) [uBlockOrigin/uBlock-issues/issues/57#issuecomment-394481405](https://github.com/uBlockOrigin/uBlock-issues/issues/57#issuecomment-394481405)
- (08.2018) [uBlockOrigin/uBlock-issues/issues/177#issuecomment-414500231](https://github.com/uBlockOrigin/uBlock-issues/issues/177#issuecomment-414500231)
- (10.2018) [uBlockOrigin/uBlock-issues/issues/273#issuecomment-430796056](https://github.com/uBlockOrigin/uBlock-issues/issues/273#issuecomment-430796056)
- (11.2018) [uBlockOrigin/uBlock-issues/issues/294#issuecomment-434950694](https://github.com/uBlockOrigin/uBlock-issues/issues/294#issuecomment-434950694)
- (11.2018) [uBlockOrigin/uBlock-issues/issues/294#issuecomment-435066706](https://github.com/uBlockOrigin/uBlock-issues/issues/294#issuecomment-435066706)
- (04.2021) [uBlockOrigin/uBlock-issues/issues/1562#issuecomment-824048891](https://github.com/uBlockOrigin/uBlock-issues/issues/1562#issuecomment-824048891)
- (06.2022) [uBlockOrigin/uBlock-issues/issues/2139#issuecomment-1153992778](https://github.com/uBlockOrigin/uBlock-issues/issues/2139#issuecomment-1153992778)
- (07.2024) [uBlockOrigin/uBlock-issues/issues/3217#issuecomment-2227376037](https://github.com/uBlockOrigin/uBlock-issues/issues/3217#issuecomment-2227376037)

Hence there is no point in spamming the issue tracker by creating new invalid issues over and over, new threads will be labeled as `invalid` or `duplicate` and closed.

### Tor

Since by default Tor browser runs in Private mode (Incognito), uBlock extension requires a permission "Allow this extension to run in Private Windows" to be accepted, this permission can be accepted during uBlock installation, or changed later in browser addons settings, see related links:
- extensions in Private mode: https://support.mozilla.org/en-US/kb/extensions-private-browsing
- related uBlock issue: [ublock doesn't work on Tor](https://github.com/uBlockOrigin/uBlock-issues/issues/3330)
- about Private mode: https://support.mozilla.org/en-US/kb/private-browsing-use-firefox-without-history
- ongoing discussion regarding shipping uBlock with Tor browser by default:
[Add uBlock Origin to the Tor Browser](https://gitlab.torproject.org/tpo/applications/tor-browser/-/issues/17569)
- other uBlock & Tor related issues:
  - https://github.com/uBlockOrigin/uBlock-issues/issues?q=in%3Atitle+tor
  - https://github.com/gorhill/uBlock/issues?q=in%3Atitle+tor

### Kiwi

uBlock most likely will work in Kiwi, but since Kiwi is not officially supported by uBlock, some issues might occur, see related issues:
- https://github.com/uBlockOrigin/uBlock-issues/issues?q=in%3Atitle+kiwi

### Brave

Since the deprecation of MV2, uBO has been Brave-hosted, which means Brave has been hosting uBO and few other MV2 extensions in its own repository:
- https://brave.com/blog/brave-shields-manifest-v3/
- https://github.com/uBlockOrigin/uBlock-issues/discussions/3821