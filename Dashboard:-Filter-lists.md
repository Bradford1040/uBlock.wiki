- Back to [[Wiki home|Home]]
- Back to [Dashboard](./Dashboard)

***

- [Filter list licenses](./Filter-list-licenses)

***

The _Filter lists_ pane is where you subscribe to filter lists that feed into uBlock Origin (uBO)'s [static filtering engine](./Overview-of-uBlock's-network-filtering-engine:-details#static-filtering).

The picture below shows uBO's default selection of filter lists. You can add more or remove some filter lists already selected by default. (Most other blockers only enable EasyList.)

[Hosts files](./Static-filter-syntax#hosts-files) are also supported, by default two Hosts lists are shipped with uBlock: "Peter Lowe’s Ad and tracking server list" (enabled by default) and "Dan Pollock’s hosts file" (disabled by default).

If you remove filter lists, keeping the _uBlock filters_ is strongly recommended due to their optimization for uBO.

The likelihood of page breakage increases with more filter lists added. When this issue occurs, you should report it to the maintainers of the corresponding filter list or create an exception filter to fix it for yourself.

![Filter lists pane](https://github.com/user-attachments/assets/1879fc88-09bc-4de4-9e2f-3834a6ab396a)

---

uBO [discards duplicate filters](./Launch-and-filter-lists-load-performance), so the number of filters used within a filter list depends on how many duplicates were detected inside the filter list (internal duplicates) and in other filter lists as well (duplicates between filter lists, including "_My filters_"), therefore situations may occur in which a filter list shows that not all of its filters are used, for example "used 9000 out of 10000" or even "0 filters used out of xxxxx" - in the latter case this means that there are at least 2 identical filters lists (for example "_uBlock filters – Cookie Notices_") or one of them is bigger and contains the smaller embeded inside. The order in which filter lists get loaded into memory is undefined, therefore number of filters used in each filter list might change every time filter lists are changed or updated.

When you hover the cursor over the clock icon of a filter list, a tooltip will display the last updated time. If you click the clock icon, uBO will mark the list as out-of-date. Outdated lists will be automatically updated in the background when you check the _Auto update filter lists_ option. You can force update outdated lists immediately by clicking the _Update now_ button.

Related: [Launch and filter lists load performance](./Launch-and-filter-lists-load-performance)

***

### Update now

![_"Update now"_ button](https://user-images.githubusercontent.com/585534/143616552-94dd8b15-d33c-4d45-97bd-2f73f95972ba.png)

This button is available only if there is at least one filter list that is out of date. You can force an update of all outdated filter lists.

When a filter list gets updated using a newer version from its remote location, a clock icon will appear next to it. You can force an update of a single filter list by clicking the clock icon. Clicking this icon will reset the last updated timestamp, remove its content from storage, and cause the _Update now_ button to become available.

![update by clock icon](https://user-images.githubusercontent.com/886325/148108034-73419703-10a1-4f72-af4b-5dd5231fface.gif)

Forcing an update of the "uBlock filters" entry will also update additional resources when possible. (On Chromium-based browsers and development builds, the Resources Library used by [scriptlet injection](./Static-filter-syntax#scriptlet-injection) gets updated.)

***

### Purge all caches

![_"Purge all caches"_ button](https://user-images.githubusercontent.com/585534/143480823-7b54e49d-fea7-4416-963d-c679243c770d.png)

[Removed in 1.54.1b11](https://github.com/gorhill/uBlock/commit/bd7ce412244691290ca134aa344b831aa8f41c53).

This will reset the "last update" timestamp for all of the subscribed filter lists. Essentially, this will cause all filter lists to become out of date. This can be used to force an update of all filter lists.

Clicking this button with <kbd>Shift</kbd> (version [before 1.34](https://github.com/gorhill/uBlock/commit/972feae05d22239c46b837e64001f9f322724585) required also <kbd>Ctrl</kbd>) pressed will remove all locally cached content of filter lists, which will force uBO to rebuild all of its databases from the beginning.

The discussion should be continued in already existing main discussion threads:
- [Remove "Purge all caches" button](https://github.com/uBlockOrigin/uBlock-issues/discussions/3022)
- [Reference answer to "Is it possible to automate 'purge all caches' + 'update now' [every x minutes]?"](https://github.com/uBlockOrigin/uBlock-issues/discussions/2958)

because there already exists a big pile of unnecessarily created duplicates:
- [Unable to Purge and Manually update Filter list as NEEDED for YouTube.](https://github.com/uBlockOrigin/uAssets/issues/22028)
- [Clear cache button disappeared](https://github.com/uBlockOrigin/uBlock-issues/discussions/3081)
- [Purge gone?](https://github.com/uBlockOrigin/uAssets/discussions/22043)
- [BUG missing purge cached filter lists](https://github.com/uBlockOrigin/uBlock-issues/issues/3090)
- [Purge All Cache is gone](https://github.com/uBlockOrigin/uBlock-issues/issues/3112)
- [Auto update filter list / add back purge button](https://github.com/uBlockOrigin/uBlock-issues/issues/3263)

hence there is no point in spamming the issue tracker by creating new duplicates over and over, new threads will be labeled as `invalid` or `duplicate` and closed.

***

### Auto-update filter lists

If you check this option, uBO will automatically update the currently selected filter lists at regular intervals. This option is checked by default (recommended).

Filter lists are automatically updated according to _expiration time_ defined by:
- the _Diff-Expires_ directive if list is compatible with [differential updates](https://github.com/ameshkov/diffupdates) (uBO [1.54.0+](https://github.com/gorhill/uBlock/releases/tag/1.54.0)) (in "uBlock filters" currently set to around 5 hours),
- the [_Expires_ directive](https://help.adblockplus.org/hc/en-us/articles/360062733293-How-to-write-filters#special-comments) if present in the filter list header,
- or the `updateAfter` attribute if found in the list entry in [`assets.json`](https://github.com/gorhill/uBlock/blob/master/assets/assets.json),
- or every 5 days by default.

Don't worry if you sometimes notice that some of your lists are marked "⚠️ Out of date" or some of them appear to update every time you open the dashboard. uBO updates filters lists in periodic sessions. In regular browser usage, the first one begins [`autoUpdateDelayAfterLaunch`](./Advanced-settings#autoupdatedelayafterlaunch) (105) seconds after uBO (your browser) is started. Lists found to be outdated (for which _expiration time_ passed) are then downloaded in [`autoUpdateAssetFetchPeriod`](./Advanced-settings#autoupdateassetfetchperiod) (15) seconds intervals. After this update session ends, uBO will wait [`autoUpdatePeriod`](./Advanced-settings#autoupdateperiod) (1) hour to start updating filters again. Update session will also be triggered by opening the dashboard, that's why you may notice it more often. As you see, there can be periods of time between update sessions, where your lists appear to be outdated, but it's normal update cycle and filter lists are still functional even when "expired" (just that they are a bit older and therefore might not contain the newest filters). In irregular browser usage, when your lists expiration time is exceeded more than twice, uBO will trigger "emergency" update, which should give you all your lists updated in below one minute after start.


Note: As for AdGuard filter lists in uBlock Origin: AdGuard uses a different way to encode diff-expires, currently there is no code yet in uBO to deal with AdGuard's differential update approach, hence their filter lists in uBO lack _Diff-Expires_ directive, and have only _Diff-Path_, which means that differential updates for AdGuard lists work only in AdGuard, while in uBlock Origin they fallback to regular _Expires_ directive, which is set to 5 days currently in their fiter lists, related issue: [Filter list with "Diff-Path" but without "Diff-Expires:"](https://github.com/uBlockOrigin/uBlock-issues/discussions/3282).

***

### Parse and enforce cosmetic filters

Uncheck this option if you do not want cosmetic filters from various filter lists to be parsed and enforced. This option is mostly of interest for those who want to further reduce uBO's memory and CPU footprint. Cosmetic filtering has no value privacy-wise, its only purpose is to [hide elements](./Does-uBlock-Origin-block-ads-or-just-hide-them%3F) on a web page that can't be blocked otherwise. An example of this is the ads served with some Google Search results.

Note that if you disable this option, your own custom cosmetic filters in `My Filters` (if any) will still be enforced.

***

### Ignore generic cosmetic filters

Generic cosmetic filters are those cosmetic filters that are meant to apply on all websites. Though handled efficiently by uBO, generic cosmetic filters may still end up contributing measurable memory and CPU overhead on some web pages, especially the large and long-lived ones.
Enabling this option will eliminate the memory and CPU overhead added to web pages as a result of handling generic cosmetic filters, and also lower the memory footprint of uBO itself.
This option can be enabled on very low-end devices, but mind that some filter lists (EasyList Cookie for ex.) rely on generic cosmetic filters a lot, so they may pretty much stop working.

***

### Suspend network activity until all filter lists are loaded

This setting suspends network activity until uBO has loaded all filter lists into memory.

In Firefox-based browsers, this setting is enabled by default. Disabling it gives the option to potentially speed up page load at browser launch, at the cost of possibly not properly filtering network requests as per filter lists or rules.

In Chromium-based browsers, this setting is disabled by default, since Chromium-based browsers do not support natively suspending network requests.<sup>2</sup> Enabling this setting in Chromium-based browsers _may_ lead to negative side-effects at browser launch.

See [uBlock Origin works best on Firefox / Browser launch](./uBlock-Origin-works-best-on-Firefox#browser-launch).

<sub>__1__ New in [1.41.0](https://github.com/gorhill/uBlock/commit/925c8d5d0c37dbc1f82e57a92e74350de2c5eab1).</sub><br>
<sub>__2__ This setting will use any mechanism on the platform not supporting network activity suspension to mitigate the improper filtering of network requests at launch. For example, in Chromium-based browsers it's not possible to suspend network activity, in which case this setting will only force a reload of the webpage once uBO is fully loaded, if that still doesn't work, an user can force manually a reload of the webpage.<sub>

***

### Search box

New in [uBO 1.50.0](https://github.com/gorhill/uBlock/releases/tag/1.50.0), useful to quickly and easily find specific filter lists. uBO's built-in search box is more powerful than browser's built-in search box, and has several benefits over it, because was specifically designed for uBO, comparision is available here: https://github.com/uBlockOrigin/uBlock-issues/discussions/3367#discussioncomment-10567527

![search_box_1](https://github.com/user-attachments/assets/f9d7ab5b-f5f2-4857-a13c-25742c60722f)

***

### Stock filter lists

This is a collection of various filter lists, grouped by purpose. To use a specific filter list, just select it through its checkbox. Any change in the selection of filter lists must be committed by using the _Apply change_ button, which will appear if and only if the current selection of filter lists differs from the previous selection of filter lists.

#### Important

The more filter lists are selected, the higher the likelihood of websites breakages and interferrences between filter lists. The quality of the selected filter lists also affects the likelihood of website breakage. The _EasyList_ and _AdGuard_ -related filter lists are high-quality filter lists, as they are actively maintained. Hence to avoid possible websites breakages and interferrences between different filter lists, some non-uBlock filter lists are unchecked by default and need to be manually enabled by users at their own risk, and breakages caused by such additional filters lists are to be reported to issue trackers of the lists, for example: https://github.com/easylist/easylist or https://github.com/AdguardTeam/AdguardFilters, because https://github.com/uBlockOrigin/uAssets tracker is mainly reserved for issues related to uBlock's stock filter lists. However, issues with the `AdGuard/uBO – URL Tracking Protection` built-in filter list should be still reported to uAssets because uBO uses a custom version of the list which first needs to be investigated by uBO team and if the issue is with AdGuard list the team will relay the issue to Adguard.

#### AdGuard filter lists in uBlock

Given a fact that both uBlock and [AdGuard](https://adguard.com/en/adguard-browser-extension/overview.html), are similiar-purposed blockers and have high compatibility with each other, there are several [AdGuard's filter lists](https://adguard.com/kb/general/ad-filtering/adguard-filters/#adguard-filters) available in uBlock. 

However keep in mind that some of them are slightly modified and adapted by AdGuard for better compatibility with uBlock, as a result, they might be stored separately from each other, for example `AdGuard – Ads` (Base Filter) list used by AdGuard browser extensions is stored in:
[LINK for AdGuard](https://raw.githubusercontent.com/AdguardTeam/FiltersRegistry/master/filters/filter_2_Base/filter.txt), while `AdGuard – Ads` used in uBlock is stored in: [LINK for uBlock](https://filters.adtidy.org/extension/ublock/filters/2_without_easylist.txt). 

Additionaly, `AdGuard – Ads` (Base Filter) list in AdGuard is combined with `EasyList`, while in uBlock, `EasyList` and `AdGuard – Ads` exist separately.

There is also `AdGuard/uBO – URL Tracking Protection` list that was originally derived from [AdGuard URL Tracking filter](https://raw.githubusercontent.com/AdguardTeam/FiltersRegistry/master/filters/filter_17_TrackParam/filter.txt) but then is modified and enhanced by uBO team. 

Also, 100% compatibility all the time between uBO and AG extensions, even when using the same filter list, is not guaranteed, because some filters might be just not 100% compatible, like it's not guaranteed that the same website will work/look 100% same in different browsers (for example: Firefox vs Chrome), related issue: [Same filters and diff extensions but diff results, why?](https://github.com/uBlockOrigin/uAssets/discussions/24340)

By the way, there is also ongoing discussion regarding supporting uBlock filter lists in AdGuard: [Add «uBlock Filters»](https://github.com/AdguardTeam/FiltersRegistry/issues/654).

#### Block Outsider Intrusion into LAN

More information in related discussions:
- [Possibility of Blocking Requests to localhost and Reserved IP Addresses by websockets?](https://github.com/uBlockOrigin/uBlock-issues/issues/1070)
- [Block access to 127.0.0.1/localhost and LAN address from the internet](https://github.com/uBlockOrigin/uAssets/issues/4318)
- [Why is 0.0.0.1 blocked?](https://github.com/easylist/easylist/issues/19041)
- [question about "Block Outsider Intrusion into LAN"](https://github.com/uBlockOrigin/uBlock-issues/discussions/3344)

The discussion / issues should be continued in already existing main discussion threads, there is no point in spamming the issue tracker by creating new duplicates over and over, new threads will be labeled as `invalid` or `duplicate` and closed.

***

### 3rd-party filter lists

#### Adding Manually

To add a 3rd-party filter list, place a checkmark next to _Import_ under the _Custom_ section near the bottom of the _Filter lists_ pane. Paste the URL of the filter list into the text area that appears below. (You can add multiple filter lists at once; however, only one URL per line. Invalid URLs will be silently ignored). These filter lists are automatically updated regularly.

![custom-filter-lists](https://user-images.githubusercontent.com/886325/41821466-99d67040-77e1-11e8-9973-08f9fe4f4049.png)

To remove a 3rd-party filter list, click the trash can icon at the end of the filter list name. Then click on the _Apply changes_ button. The removed filter list will disappear.

#### Adding via Approved External Websites

You can subscribe to 3rd-party filter lists by clicking on a link for them on these approved external websites.

`https://easylist.to/*`  
`https://*.fanboy.co.nz/*`  
`https://filterlists.com/*`  
`https://forums.lanik.us/*`  
`https://github.com/*`  
`https://*.github.io/`  
~~`https://*.letsblock.it/*`~~ - New in [1.41.7b0](https://github.com/gorhill/uBlock/commit/26048a11bcd002cafc4b2b2fdcb709115a2e07e4). Removed in [1.57.1b3](https://github.com/gorhill/uBlock/commit/98a600698e25533ea1bf9c228885791cee5fa636).

This list is not intended to be expanded.

#### Adding via Right-click

You can subscribe to 3rd-party filter lists by right-clicking on a link for them and selecting "Subscribe to filter list..." from the contextual menu. This works regardless of the site on which the link is hosted.

Links to filter lists may be of the following forms:

`abp:subscribe?location=encoded-url&title=optional-encoded-title`  
`ubo:subscribe?location=encoded-url&title=optional-encoded-title`  
`https://subscribe.adblockplus.org/?location=encoded-url&title=optional-encoded-title`  

For example, <https://subscribe.adblockplus.org/?location=https%3A%2F%2Fraw.githubusercontent.com%2Fgorhill%2FuBlock%2Fmaster%2Fdocs%2Ftests%2Fstatic-filtering-parser-checklist.txt&title=Static%20Filtering%20Parser%20Checklist>.

#### Unsupported filter lists (bad lists):

Starting with [uBO 1.30.0](https://github.com/gorhill/uBlock/releases/tag/1.30.0) some filter lists are intentionally blocked in uBO for security / compatibility / stability reasons. The concept of "bad list" has been introduced, to prevent users from unwittingly end up using what are deemed ["bad lists" by the uBO team](https://github.com/uBlockOrigin/uAssets/blob/master/filters/badlists.txt). If the imported filter list gets blocked, its filters count will be displayed as "0 used out of 0". Some "bad lists" will be completely ignored and importing them will be forbidden by uBO.  This restriction can be bypassed by users by simply appending a dummy query parameter to the URL of the list. 
Related commits:
- [Add support for blocklist of filter lists](https://github.com/gorhill/uBlock/commit/23f08f027460b5d0c0436357f866d6c48b8df701)
- [Add concept of "really bad list" to badlists infrastructure](https://github.com/gorhill/uBlock/commit/4150c17f4a6e1b3bd0c68b91da74c358a92c03ad)

Related issues/discussions:
- https://github.com/uBlockOrigin/uBlock-issues/issues/1331
- https://github.com/uBlockOrigin/uBlock-issues/discussions/2528#discussioncomment-5223264
- https://github.com/uBlockOrigin/uBlock-issues/issues/3476