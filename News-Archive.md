  <h3 id="n2019-07-27"><b>Replicated PrefBar screenshot with up-to-date technology</b></h3>

<p>
As the PrefBar addons.mozilla.org page is no longer available, I decided
 to host some old screenshots here, to show what PrefBar used to be.
</p>
<p>
While going over the screenshots, I thought: "Wouldn't it be interesting
 to replicate the most recent screenshot with replacement Addons?".
</p>
<p>
Here is the screenshot that I used to show some features that I actually used:<br>
<img src="images/amo1.png" width="640" height="331" alt="Screenshot with PrefBar toolbar items">
</p>
<p>
And this is the same without PrefBar at all:<br>
<img src="images/new_prefbar.png" width="722" height="396" alt="Screenshot with some replacement Addons">
</p>
<p>
Used Addons:
</p>
<ul>
<li><a href="https://addons.mozilla.org/firefox/addon/togglereferrer/">Toggle Referrer</a></li>
<li><a href="https://addons.mozilla.org/firefox/addon/disable-javascript/">Disable JavaScript</a></li>
<li><a href="https://addons.mozilla.org/firefox/addon/undoclosetabbutton/">Undo Close Tab</a></li>
<li><a href="https://addons.mozilla.org/firefox/addon/empty-cache-button/">Empty Cache Button</a></li>
<li><a href="https://addons.mozilla.org/firefox/addon/uaswitcher/">User-Agent Switcher</a></li>
</ul>
<p>
I didn't add anything to toggle Flash. I have uninstalled Flash completely on all my devices years ago.
</p>

  <div class="newsfoot">2019-07-27 - Manuel Reimer</div>
  <hr class="newssep">

  <h3 id="n2019-07-19"><b>Alternative global website color toggler available</b></h3>

<p>
I've already created a website color toggler which works per tab: <a href="https://addons.mozilla.org/firefox/addon/togglewebsitecolors/">Toggle Website Colors (Tab)</a>.
 This solution has the advantage that it only changes colors on one tab 
and doesn't modify all other tabs and windows. This works well for 
everyone who wants to have something handy for some rare cases where 
websites have bad readable colors.
</p>
<p>
But this "per tab" solution pointed out to have some limitations for 
everyone who wants to remove author-defined colors for all websites (for
 some kind of "global dark theme). In the meantime the Firefox built-in 
color toggle feature, which was used by PrefBar, also got available to 
WebExtensions, so it is now possible to offer this as a second option 
for toggling website colors: <a href="https://addons.mozilla.org/firefox/addon/toggleglobalcolors/">Toggle Website Colors (Global)</a>.
</p>
<p>
So now you have the choice: Selective "per tab" color toggling, which 
may have some limitations as it is limited to what I can do with CSS 
without breaking too much pages, or the "global" color toggling, which 
controls a Firefox feature inside the renderer.
</p>
      
  <div class="newsfoot">2019-07-19 - Manuel Reimer</div>
  <hr class="newssep">

  <h3 id="n2019-01-23"><b>Some more "toggle icons" finished</b></h3>
  
<p>
Actually these "toggle thingies" are surprisingly easy to make, so I've made a few more:
</p>
<ul>
  <li><a href="https://addons.mozilla.org/firefox/addon/togglecache/">Toggle Cache</a></li>
  <li><a href="https://addons.mozilla.org/firefox/addon/toggleanigif/">Toggle Animated GIF</a></li>
  <li><a href="https://addons.mozilla.org/firefox/addon/togglecookies/">Toggle Cookies</a></li>
</ul>
      
  <div class="newsfoot">2019-01-23 - Manuel Reimer</div>
  <hr class="newssep">

  <h3 id="n2019-01-13"><b>Another replacement addon ready: Toggle Fonts</b></h3>
  
<p>
If you want to toggle website fonts with just one click (just like the 
PrefBar "Fonts" checkbox allowed to do), then feel free to try my latest
 Addon:
</p>
<p>
<a href="https://addons.mozilla.org/firefox/addon/togglefonts/">Toggle Fonts</a>
</p>
      
  <div class="newsfoot">2019-01-13 - Manuel Reimer</div>
  <hr class="newssep">

  <h3 id="n2018-06-23"><b>Replacement for the Language menulist available</b></h3>
  
<p>
After some time, I decided to create another "PrefBar functionality replacement Addon".
</p>
<p>
To test multilingual websites it may be required to switch the browser 
language, sent to the webserver, to test the automatic language switch 
on the webserver. This is what my new Addon "Language Switch" is meant 
for. You may create a list of language identifiers, in the way you need 
it for your testing, just like it was possible with PrefBar.
</p>
<p>
You may find the new Addon here: <a href="https://addons.mozilla.org/firefox/addon/languageswitch/">Language Switch</a>
</p>
      
  <div class="newsfoot">2018-06-23 - Manuel Reimer</div>
  <hr class="newssep">

  <h3 id="n2017-10-21"><b>Standalone replacement for "Referrer checkbox" available</b></h3>
  
<p>
I've created a simple "Referrer toggle" Addon for everyone who wants to 
disable this "feature" by default. It is already reviewed by Mozilla and
 can be installed from here: <a href="https://addons.mozilla.org/firefox/addon/togglereferrer/">Toggle Referrer</a>
</p>
      
  <div class="newsfoot">2017-10-21 - Manuel Reimer</div>
  <hr class="newssep">

  <h3 id="n2017-07-03"><b>Standalone replacement for "Page2Image" button available</b></h3>
  
<p>
If you need a "Firefox 57 proof" replacement for the "Page2Image" button, please have a look at this one: <a href="https://addons.mozilla.org/firefox/addon/savescreenshot/">Save Screenshot</a>.
</p>
      
  <div class="newsfoot">2017-07-03 - Manuel Reimer</div>
  <hr class="newssep">

  <h3 id="n2017-06-05"><b>Standalone addon available which replaces 
"Colors" checkbox. Migration planning list online. Please tell me which 
buttons you need!</b></h3>
  
<p>
My second standalone "PrefBar button" is online: <a href="https://addons.mozilla.org/de/firefox/addon/togglewebsitecolors/">Toggle Website Colors</a>.
</p>
<p>
This replaces one of the most requested features: The colors checkbox. 
This makes it possible to read pages with a bad color choice more easily
 by disabling all the colors, so you can read the text "black on white".<br>
The addon adds this feature to the browser context menu, so you don't 
need to waste space on your toolbar. This way you can have the addon 
enabled all the time and if you need to disable colors once in a while, 
it is directly availble.
</p>
<p>
I've also published a page with my <a href="http://prefbar.tuxfamily.org/migration.html">current migration planning</a>. Please tell me if you still use some of the buttons, either via <a href="http://prefbar.tuxfamily.org/help/feedback.html">mail</a> or on the <a href="http://prefbar.tuxfamily.org/community.html">mozillazine forum thread</a>!
 Please also tell me if you did own buttons and want me to port them to 
WebExtensions. Otherwise it would be your job to do this until Firefox 
57 is out!
</p>
      
  <div class="newsfoot">2017-06-05 - Manuel Reimer</div>
  <hr class="newssep">

  <h3 id="n2017-05-06"><b>First standalone addon available which replaces "Restore Tab" button on PrefBar</b></h3>
  
<p>
I've created a first standalone Addon to replace the "Restore Tab" button, which was provided by PrefBar, so far.
</p>
<p>
You can download "Undo Close Tab" button from here: <a href="https://addons.mozilla.org/firefox/addon/undoclosetabbutton/">Undo Close Tab</a>
</p>
<p>
I strongly recommend everyone to remove "Restore Tab" from PrefBar and get the new Addon as replacement.
</p>
<p>
I'm still working on some more buttons, but some of them need API which 
is only available with Firefox 54. So stay tuned for further updates on 
more Addons.
</p>
<p>
Just as a reminder: My plan is to port all buttons, that <b>I need</b> 
into standalone Addons. PrefBar itself will no longer work with Firefox 
57 and higher! If there are PrefBar buttons, you don't want to loose, 
then please tell me so we can find a possible solution.
</p>
      
  <div class="newsfoot">2017-05-06 - Manuel Reimer</div>
  <hr class="newssep">


<h3 id="n2017-02-12"><b>Text URL or "TXTURL" button replaced by Firefox builtin feature</b></h3>
  
<p>
I've got some reports, that the "TXTURL" button no longer works. Yes, this is true as the new Firefox backend (electrolysis) would basically require a rewrite of this button. But as Firefox itself has a feature like this, I'm not going to do this.
</p>
<p>
To open a "not linked" URL, just do the following:
</p>
<ul>
<li>Select the full URL you want to open.</li>
<li>Right-click the selection</li>
<li>The first four items in the opened context menu give you options to open the selected link in the current tab, a new tab, a new window or a new private window.</li>
</ul>
<p>
I consider this as the official replacement of the mentioned button. The TXTURL button has been removed from the button database.
</p>
  
  <div class="newsfoot">2017-02-12 - Manuel Reimer</div>
  <hr class="newssep"/>

  <h3 id="n2016-08-01"><b>Update about successor of PrefBar</b></h3>
  
<p>
I already got some feedback from PrefBar users about how they use PrefBar. Please keep discussing in the <a href="http://prefbar.tuxfamily.org/community.html">forum thread</a> or send me <a href="http://prefbar.tuxfamily.org/help/feedback.html#myaddress">mails</a>.
</p>
<p>
In my first post about the possible future situation, I may have underestimated the API situation (status of the future WebExtensions API) a bit. As Mozilla is already asking developers to use the new API for new Addons, I thought it would be more feature-complete, but in fact I think they are doing this to get feedback about which features are missing by developers.  To be honest, I don't have time for that. I'll start with the new API as soon as it is at least 80% feature-complete. So far it seems like it may take pretty much time until I even can do first trys with it.
</p>
<p>
I did a first try to replace a few PrefBar buttons with individual (existing) Addons on my system and started with a simple thing: "Restore Tab". I found two Addons that would fit for that but both seem to be unmaintained and both had at least minor bugs. They also both depend on XUL and XPCOM, just as PrefBar does, so if these technologies are no longer available, they stop working, too.
</p>
<p>
The next problem is, that there is no API function in the WebExtensions API to restore a tab. Even Google Chrome doesn't have this. The Google Chrome Addons, which do this, seem to handle their own tab history.
</p>
<p>
Then I found the following website </a href="http://arewewebextensionsyet.com/#chrome">http://arewewebextensionsyet.com/#chrome</a> which shows that Mozilla doesn't even have 40% compatibility with the feature set of Google Chrome (first browser which based Addons on "WebExtensions" API) which is known to have a somewhat limited API. Mozilla's plan was to add more features, later, to make stuff possible which is impossible with the Chrome API. Maybe this will even cover a simple "tab.restore" API call.
</p>
<p>
To make a long story short: I think it is far too early to a) worry about PrefBar and b) think about developing a replacement tool. But I also think it is good to communicate early so people can give feedback, allowing me to come up with a good replacement as soon as possible.
</p>
  
  <div class="newsfoot">2016-09-04 - Manuel Reimer</div>
  <hr class="newssep"/>

  <h3 id="n2016-08-28_2"><b>A few words about the future of PrefBar</b></h3>
  
<p>
The most important first: Unlike other Addon developers, who decided to stop developing their Addon with the <a href="https://blog.mozilla.org/addons/2015/08/21/the-future-of-developing-firefox-add-ons/">announcement of the deprecation of XPCOM and XUL</a>, I won't do so. At least not now and not in the foreseeable future.
</p>
<p>
PrefBar started in a time where customizable toolbars were not possible at all in Mozilla. The only way to do this in the Mozilla browser was PrefBar.
<br/>
Addon development was a nightmare, too. Many different files had to be written and placed at exactly the right place in different languages (Javascript, XUL, RDF, ...).
<br/>
Installing new features without browser restart was impossible while PrefBar allowed to load buttons dynamically without restarting the browser.
<br/>
Even "addons.mozilla.org" didn't exist, so it was difficult to find the right Addon for the right task. As PrefBar integrated many needs in one Addon, this simplified things a lot and with the simple "button import" feature, there was one central place to get more features.
</p>
<p>
But over the time things have changed.
<br/>
Firefox got a very nice user interface, allowing you to change nearly any aspect of the interface with just a few clicks. PrefBar somehow got modified by me to integrate at least at a basic level with this UI, but it has some downsides. For example the buttons still are bound to the PrefBar toolbar "container" and have to be moved as group inside the Firefox customize dialog.
<br/>
Sharing "buttons" (or better full Addons) is now easier, too. Mozilla has launched "addons.mozilla.org" some time ago where you can easily search the addons for your needs.
<br/>
Even creating Addons got much simpler. Especially with the new WebExtensions API, currently in development by Mozilla. This new API is still far from complete but it will simplify Addon development a lot. Installing Addons without browser restart? No problem if Addon is designed to be loaded dynamically!
</p>
<p>
One big downside of the "All in one" attempt of PrefBar is, that I only use a fragment of the features myself. I depend on feedback of users if a feature, I don't use myself, gets broken. Unfortunately I only get feedback very rarely, so it may happen that some features keep broken for months. I'm almost 100% sure that at least one of the buttons in the upcoming 7.1 release is still broken. I don't have the time to test them all with every new release!
</p>
<p>
So in my opinion the whole PrefBar concept somehow got obsolete. I would prefer to get my "buttons" from addons.mozilla.org and to move them to everywhere I want in the Firefox GUI.
<br/>
My plan is to wait until the whole "WebExtension thing" gets critical. Meaning that the first "Servo based" Firefox is in Beta or Mozilla decides to disable XUL based Addons in the Gecko based Firefox.
<br/>
At that time I'll see if there are Addons available which fit my needs. If they are missing or are not ported to WebExtension, I'll create the missing Addons, but only in the form "one tool for one need". No more "all in one" attempts!
</p>
<p>
I don't know when this will happen and so far the WebExtensions API is still very basic and misses many features.
<br/>
Maybe it still takes several years...
<br/>
I'll keep updating PrefBar as long as possible and as long as XUL addons are possible in Firefox, but I'll move over to single addons (which will be linked here in some kind of "how to migrate" list) as soon as Mozilla definitively drops XUL from Firefox.
</p>
  
  <div class="newsfoot">2016-08-28 - Manuel Reimer</div>
  <hr class="newssep"/>

  <h3 id="n2016-08-28"><b>PrefBar 7.1 is on its way</b></h3>
  
<p>
PrefBar version 7.1 is waiting for review. This version should fix some of the latest bugs with current browsers. It also removes some obsolte stuff. Please have a look at the <a href="http://prefbar.tuxfamily.org/help/newstuff.html#v7.1">Changelog</a> for detailled information.
</p>
  
  <div class="newsfoot">2016-08-28 - Manuel Reimer</div>
  <hr class="newssep"/>

  <h3 id="n2015-06-14"><b>Two new howtos available.</b></h3>
  
<p>
Yan Li sent two howtos to be published on the PrefBar homepage. Thank you very much for sharing your work!
</p>
<p>
In the navigation you find the howtos below "Documentation". The new entries are:
</p>
<ul>
  <li>
<a href="howtos/icons.html">How to use icons instead of text labels on PrefBar buttons.</a>
  </li>
  <li>
<a href="howtos/tooltip.html">How to attach tooltips to PrefBar buttons</a>
  </li>
</ul>
  
  <div class="newsfoot">2015-06-15 - Manuel Reimer</div>
  <hr class="newssep"/>

  <h3 id="n2015-06-05"><b>PrefBar 7.0 available</b></h3>
  
<p>
As PrefBar 6.6 did not get the review, required to be distributed as update, I had to rewrite a few things. The way, how code is executed, was changed completely. As this is no small change and may cause some buttons to fail (I'll check the buttons in the online database as soon as possible and publish updates where needed) I decided to publish this as "7.0". Please report any problems you find.
</p>
<p>
This release is prepared for the upcoming "multiprocess support" (electrolysis) in Firefox. I at least tried to keep compatible with older Firefox versions, but I'm only testing with the latest final and with an up-to-date nightly version. If something fails, please report.
</p>
<p>
<a href="http://forums.mozillazine.org/viewtopic.php?p=14187227#p14187227">Comments</a>
</p>
  
  <div class="newsfoot">2015-06-05 - Manuel Reimer</div>
  <hr class="newssep"/>

  <h3 id="n2015-05-13"><b>PrefBar 6.6 RC1 available</b></h3>
  
<p>
To fix a few of the current problems (non-working colors checkbox, non-working button import from "More buttons" page, ...) I've prepared a release candidate for PrefBar 6.6. Please report any problems, you still have with this, either via mail or via Bugzilla.
</p>
<p>
You may download the release candidate from here: <a href="http://downloads.tuxfamily.org/prefbar/prefbar-6.6rc1.xpi">PrefBar 6.6 RC1</a> MD5: 88ae30f40f46dd0746b73026abf0a4bd
</p>
<p>
<a href="http://forums.mozillazine.org/viewtopic.php?p=14154155#p14154155">Comments</a>
</p>
  
  <div class="newsfoot">2015-05-13 - Manuel Reimer</div>
  <hr class="newssep"/>

  <h3 id="n2014-09-28"><b>PrefBar 6.5 released</b></h3>
  
<p>
A new release will be available, soon. This release contains the fix, required to clear the cache on Firefox 32 and a few smaller interface changes. For a full list of changes have a look at the <a href="http://prefbar.tuxfamily.org/help/newstuff.html#v6.5">changelog</a>.
</p>
<p>
<a href="http://forums.mozillazine.org/viewtopic.php?p=13792685#p13792685">Comments</a>
</p>
  
  <div class="newsfoot">2014-09-28 - Manuel Reimer</div>
  <hr class="newssep"/>

  <h3 id="n2014-05-21"><b>PrefBar 6.4 released</b></h3>
  
<p>
A new release is on its way. This release contains a new feature for the "Resize Menulist". Now it is possible to create entries that only set the width or height without modifying the second value. Have a look at the help system to find out how to use this.
</p>
<p>
The new release also contains many fixes for the new Firefox 29 interface (Australis). I hope that all major bugs are fixed now. If someone still has problems, then please contact me.
</p>
<p>
<a href="http://forums.mozillazine.org/viewtopic.php?p=13570835#p13570835">Comments</a>
</p>
  
  <div class="newsfoot">2014-05-21 - Manuel Reimer</div>
  <hr class="newssep"/>

  <h3 id="n2014-01-12_2"><b>Checkbox "Full Page Zoom" updated</b></h3>
  
<p>
I've updated the "<a href="http://prefbar.tuxfamily.org/buttons.html#fullpagezoom">Full Page Zoom</a>" checkbox to use a Firefox builtin feature to toggle the setting.
</p>
<p>
With this change, you no longer have to reload the page to see the effect.
</p>
  
  <div class="newsfoot">2014-01-12 - Manuel Reimer</div>
  <hr class="newssep"/>

  <h3 id="n2014-01-12"><b>PrefBar 6.3 released</b></h3>
  
<p>
As usual it will take some time until reviews are done, but in a few days, PrefBar 6.3 will ship as official compatibility update with Firefox 26.
</p>
<p>
This release also contains first fixes to get compatible with the new "Australis" theme, so give it a try if you already use an Australis based Firefox.
</p>
<p>
I've also replaced all occurrences of "Preferences Toolbar" with just "PrefBar". I don't want to advertise PrefBar to be a "toolbar" (separate bar in your browser) anymore, as this is just wrong with current PrefBar versions. You can use the "PrefBar menu" button or you can move the PrefBar button group to other toolbars. No need to use PrefBar's own toolbar!
</p>
<p>
<a href="http://forums.mozillazine.org/viewtopic.php?f=48&amp;t=2791817">Comments</a>
</p>
  
  <div class="newsfoot">2014-01-12 - Manuel Reimer</div>
  <hr class="newssep"/>

  <h3 id="n2013-08-29"><b>PrefBar 6.2.2 released</b></h3>
  
<p>
This new PrefBar version fixes a problem with the plugin toggle checkboxes on Firefox 23. The plugin toggles now work again and with Firefox 23 and above you may change how the plugin toggles work with the new preference "preferences.plugintoggle.mode".
</p>
<p>
For more informations on this new preference, and what it does, please have a look at the <a href="http://prefbar.tuxfamily.org/help/use.html#preferences.plugintoggle.mode">help system</a>.
</p>
<p>
<a href="http://forums.mozillazine.org/viewtopic.php?f=48&amp;t=2744279">Comments</a>
</p>
  
  <div class="newsfoot">2013-08-29 - Manuel Reimer</div>
  <hr class="newssep"/>

  <h3 id="n2013-07-22_2"><b>PrefBar 6.2.1 awaiting review</b></h3>
  
<p>
This is primarily a bugfix release to fix some problems with latest browser versions.
</p>
<p>
This is also the first time, I open a thread on the MozillaZine forums for discussions about the new release, or PrefBar at all. I hope this helps me to get better contact with my users and maybe someone has good ideas or feature requests for the next release ;)
</p>
<p>
Maybe it's even a good idea to drop the PrefBar mailinglist and move all discussions about PrefBar over to the MozillaZine forum platform.
</p>
<p>
The forum announce thread is linked as "Comments" at the end of this news item.
</p>
<p>
<a href="http://forums.mozillazine.org/viewtopic.php?f=48&amp;t=2731475">Comments</a>
</p>
  
  <div class="newsfoot">2013-07-22 - Manuel Reimer</div>
  <hr class="newssep"/>

  <h3 id="n2012-07-22"><b>Some buttons updated in the Button database.</b></h3>
  
  <p>
At some point I finally want to get rid of backwards compatibility with the old "RDF based" PrefBar button format. So it's a good idea to port the whole button database to the new "JSON based" format.
  </p>
  <p>
While doing so, I fixed and improved some of the buttons:
  </p>
  <p>
  The <a href="http://prefbar.tuxfamily.org/buttons.html#cleardlmgr">Clear Download Manager Button</a> now uses a PrefBar builtin function so most probably no future updates will be needed for this button.
  </p>
  <p>
  The <a href="http://prefbar.tuxfamily.org/buttons.html#clonetab">Clone Tab Button</a> and <a href="http://prefbar.tuxfamily.org/buttons.html#reloadpac">Reload Proxy Auto Config (PAC) Button</a> now works again with latest Firefox releases.
  </p>
  <p>
  The <a href="http://prefbar.tuxfamily.org/buttons.html#ebaynegs">eBayNegs Button</a> has been fixed to work with the current eBay website layout.
  </p>
  
  <div class="newsfoot">2013-07-22 - Manuel Reimer</div>
  <hr class="newssep"/>

  <h3 id="n2012-03-18"><b>PrefBar 6.1 waiting for review...</b></h3>
  
  <p>
  PrefBar 6.1 currently is waiting for review on addons.mozilla.org. The biggest new feature is the built-in Japanese translation. Thank you to Norah Marinkovic for translating PrefBar to Japanese! There are a few smaller changes, too. For a full list, please have a look at the <a href="http://prefbar.tuxfamily.org/help/newstuff.html#v6.1">Changelog</a>.
  </p>
  
  <div class="newsfoot">2012-03-18 - Manuel Reimer</div>
  <hr class="newssep"/>

  <h3 id="n2012-02-27"><b>New button "Locale Switch Menulist", updated "Online Checkbox"</b></h3>
  
  <p>
  On the "More buttons" page, you'll find a new button called "<a href="http://prefbar.tuxfamily.org/buttons.html#localeswitch">Locale Switch Menulist</a>". This is a very useful tool for addon developers, who want to test their addon in a different language, easily. Also have a look at the button description for more info.
  </p>
  <p>
  Thanks to Norah for sharing!
  </p>
  <p>
  The "<a href="http://prefbar.tuxfamily.org/buttons.html#onlinecheckbox">Online Checkbox</a>" was updated to work in current PrefBar releases. The new version properly updates, if the online status changes, and not longer throws errors on error console.
  </p>
  
  <div class="newsfoot">2012-02-27 - Manuel Reimer</div>
  <hr class="newssep"/>

  <h3 id="n2012-01-22"><b>New button set "Addon Developer Buttons"</b></h3>
  
  <p>
  This <a href="http://prefbar.tuxfamily.org/buttons.html#addondeveloper">set of buttons</a> contains 5 buttons, useful for addon development. It contains checkboxes for a few pref toggles, useful for developers, and a button, which reloads the current browser window, including all overlays, without needing to restart the full browser process!
  </p>
  <p>
  Thanks to Norah for sharing!
  </p>
  <p>
  [2012-01-26] Update: Norah sent me a new version of his button set. Now it includes 8 buttons for addon development. Please have a look at the button description for details.
  </p>
  
  <div class="newsfoot">2012-01-26 - Manuel Reimer</div>
  <hr class="newssep"/>

  <h3 id="n2011-12-08"><b>New buttons "Clear Domain Cookies" and "Tab Focus Checkbox".</b></h3>
  
  <p>
  Two new buttons are available in the button database.
  </p>
  <p>
  "<a href="http://prefbar.tuxfamily.org/buttons.html#deldomaincookies">Clear Domain Cookies</a>" clears all cookies belonging to the domain of the currently active browser tab.
  </p>
  <p>
  The <a href="http://prefbar.tuxfamily.org/buttons.html#tabfocuscheckbox">Tab Focus Checkbox</a> toggles if new tabs should be loaded in foreground or background.
  </p>
  
  <div class="newsfoot">2011-12-08 - Manuel Reimer</div>
  <hr class="newssep"/>

  <h3 id="n2011-10-17"><b>New buttons "Expire History Button" and "Permissions Menu".</b></h3>
  
  <p>
  Two new buttons are available in the button database.
  </p>
  <p>
  The <a href="http://prefbar.tuxfamily.org/buttons.html#expirehistory">Expire History Button</a> allows the user to expire and delete entries from the browser history older than a specified number of days. Thanks to David E. Ross for sharing his work.
  </p>
  <p>
  The <a href="http://prefbar.tuxfamily.org/buttons.html#permissionsmenu">Permissions Menu</a> gives quick access to the page permission dialogs for popups, images, installation and cookies (and restores access to those on SeaMonkey).
  </p>
  
  <div class="newsfoot">2011-10-17 - Manuel Reimer</div>
  <hr class="newssep"/>

  <h3 id="n2011-08-07"><b>New Button "Cookie Behavior Menulist", "Server Info Button" updated</b></h3>
  
  <p>
  A new PrefBar button is available, which allows you to have finer control on how cookies are accepted. The <a href="http://prefbar.tuxfamily.org/buttons.html#cookiebehaviormenulist">Cookie Behavior Menulist</a>. Thanks to David E. Ross for sharing his work.
  </p>
  <p>
  You may also find a updated <a href="http://prefbar.tuxfamily.org/buttons.html#serverinfo">Server Info Button</a>, which has been fixed to work with hotkeys, which caused some problems (error messages in error console) in previous versions.
  </p>
  <p>
  Please note, that both buttons require you to have PrefBar 6.0.1 installed, as the new button format can't be imported by older PrefBar releases!
  </p>
  
  <div class="newsfoot">2011-08-07 - Manuel Reimer</div>
  <hr class="newssep"/>

  <h3 id="n2011-07-28"><b>PrefBar 6.0.1 waiting for review</b></h3>
  
  <p>
  Exactly 20 days ago, I wrote, that PrefBar 6.0 will be available, soon.
  </p>
  <p>
  Unfortunately PrefBar 6.0 had a unicode problem. The prefbar.json file was saved without unicode characters, which would cause problems for anyone who wants to use such characters anywhere in buttons.
  </p>
  <p>
  Second problem is, that I got no review for PrefBar 6.0 at AMO. One smaller modification was needed, which is a whitelist for hosts, allowed to use the "prefbar://" protocol. SeaMonkey/Firefox also have such whitelists for XPI installation and as button files have the same privileges as real addons, it is a good idea to make importing buttons as secure as installing addons.
  </p>
  <p>
  PrefBar 6.0.1 has been sent to the AMO reviewers today and I hope to get review soon. If this works this time, then you'll get automatic update to 6.0.1, soon. I hope all the bigger bugs are fixed in 6.0.1, now.
  </p>
  
  <div class="newsfoot">2011-07-28 - Manuel Reimer</div>
  <hr class="newssep"/>

  <h3 id="n2011-06-08"><b>PrefBar 6.0 is on its way</b></h3>
  
  <p>
  Some minutes ago, I've uploaded PrefBar 6.0 in its final version to addons.mozilla.org. It now will take some time until it gets reviewed by the mozilla team.
  </p>
  <p>
  Most important changes: Support for SeaMonkey 2.2 and higher and complete port away from RDF as datasource format. Mozilla also started to reduce their usage of RDF in Firefox, so this format has no future. In the past, RDF caused more workarounds than it actually did what it should, so this change also improves code quality a lot.
  </p>
  <p>
  Full changelog, as always, in the <a href="http://prefbar.tuxfamily.org/help/newstuff.html#v6.0">online help system</a>.
  </p>
  
  <div class="newsfoot">2011-07-08 - Manuel Reimer</div>
  <hr class="newssep"/>

  <h3 id="n2011-07-03"><b>PrefBar 6.0 RC2 available.</b></h3>
  
  <p>
  Some bugs have been reported to me (thank you very much to the reporters!), so I'll create a second RC to allow interested people to test the current status with all bugs, I got reported, fixed.
  </p>
  <p>
  You may get PrefBar 6.0 RC2 <a href="http://downloads.tuxfamily.org/prefbar/prefbar-6.0rc2.xpi">from here</a>
  </p>
  
  <div class="newsfoot">2011-07-03 - Manuel Reimer</div>
  <hr class="newssep"/>

  <h3 id="n2011-06-27"><b>PrefBar 6.0 RC1 available. Move to tuxfamily.org.</b></h3>
  
  <p>
  Most important news first: PrefBar 6.0 RC1 is ready for testing. Maybe someone wants to help me with fixing last bugs before this one gets final?
  </p>
  <p>
  Download <a href="http://downloads.tuxfamily.org/prefbar/prefbar-6.0rc1.xpi">from here</a>
  </p>
  <p>
  Next, I want to write a few sentences about the move of PrefBar to tuxfamily.org. So far I didn't write anything about this. Main reason is, that I've found a security hole on mozdev.org about three years ago. It took me much time and many mails until finally someone even tried to resolve this issue. As a word of "thank you" they finally disabled PHP for the PrefBar project without asking me first, which actually destroyed the layout of the PrefBar homepage. I already started creating a new hosting on tuxfamily.org, as they offer more services and have a more secure hosting platform. The disabling of PHP forced me to move over to the new homepage as soon as possible.
  </p>
  
  <div class="newsfoot">2011-06-27 - Manuel Reimer</div>
  <hr class="newssep"/>

  <h3 id="n2010-10-28"><b>Some new buttons on "More buttons" page</b></h3>
  
  <p>
  I've uploaded six new buttons to the "<a href="http://prefbar.tuxfamily.org/buttons.html">More buttons</a>" page. Please have a look and import what you like.
  </p>
  
  <div class="newsfoot">2010-10-28 - Manuel Reimer</div>
  <hr class="newssep"/>

  <h3 id="n2010-10-06"><b>"Bookmarkmanager Button" download fixed, new version of "Print Menu"</b></h3>
  
  <p>
  With my last update of Bookmarkmanager Button, I missed to upload the new button file. If you are interested in an updated button, please try again, now.
  </p>
  <p>
  As someone asked me to also update "Print Menu", to work with Firefox 4.x beta versions, you may now find a new version of this button here: <a href="http://prefbar.tuxfamily.org/buttons.html#printmenu">Print Menu</a>
  </p>
  
  <div class="newsfoot">2010-10-06 - Manuel Reimer</div>
  <hr class="newssep"/>

  <h3 id="n2010-10-04"><b>Bookmarkmanager Button updated for FF 4.x beta</b></h3>
  
  <p>
  I just released a modified version of the Bookmarkmanager Button, which should work with current Firefox 4 beta versions. I don't give support for Firefox beta versions, but I thought someone may be interested in the update. You may get the button here: <a href="http://prefbar.tuxfamily.org/buttons.html#mgbookmarks">Bookmarkmanager Button</a>
  </p>
  
  <div class="newsfoot">2010-10-04 - Manuel Reimer</div>
  <hr class="newssep"/>

  <h3 id="n2010-07-23"><b>PrefBar 5.1.1 available</b></h3>
  
  <p>
I have uploaded PrefBar 5.1.1 to addons.mozilla.org, which will be available for download in a few days. This is primary a bugfix release. For a detailed list of changes, please have a look at the <a href="http://prefbar.tuxfamily.org/help/newstuff.html#v5.1.1">changelog</a>.
  </p>
  
  <div class="newsfoot">2010-07-23 - Manuel Reimer</div>
  <hr class="newssep"/>

  <h3 id="n2010-06-15"><b>New version of "Infolist Button". New button "Geolocation Checkbox"</b></h3>
  
  <p>
Two changes have been made on the <a href="http://prefbar.tuxfamily.org/buttons.html">More button</a> page:
  </p>
  <ul>
<li><a href="http://prefbar.tuxfamily.org/buttons.html#infolist">Infolist Button</a> updated: The new version of this button now supports current nightly versions, which use a new addon manager. I also removed old SeaMonkey 1.x support code in this new version.</li>
<li><a href="http://prefbar.tuxfamily.org/buttons.html#geolocation">Geolocation Checkbox</a> added: This checkbox allows to disable the <a href="http://www.mozilla.com/en-US/firefox/geolocation/">geolocation feature</a>, built into current browsers, completely. Most people won't need this, as this feature is always "opt-in", means SeaMonkey/Firefox asks you for every domain, if you want to make this page know your (mostly very inaccurate) position.</li>
  </ul>
  
  <div class="newsfoot">2010-06-15 - Manuel Reimer</div>
  <hr class="newssep"/>

  <h3 id="n2010-06-04"><b>PrefBar 5.1 available, PrefBar now on addons.mozilla.org</b></h3>
  
  <p>
Yesterday, PrefBar got reviewed by the Mozilla reviewers, so from now on, you'll find new versions here: <a href="https://addons.mozilla.org/addon/67148/">https://addons.mozilla.org/addon/67148/</a>.
  </p>
  <p>
Some of the new features, added with PrefBar 5.1, are:
  </p>
  <ul>
<li>
  New feature "Copy button" (right click on a button in PrefBar customize window and choose "Copy". This makes it easier to create own versions of built-in buttons.
</li>
<li>
  PrefBar menu now is a toolbar button, which may be placed to anywhere, you like (using browser built-in toolbar customize feature).
</li>
<li>
  Clearall button has been modified to contain some more options to clear stuff. They are all commented out in the button "onClick" code. To enable them, use the new "Copy button" feature, to create your own copy, then doubleclick the copy to edit, switch to "onClick" tab and uncomment as desired.
</li>
  </ul>
  <p>
The new release also contains many bug fixes. For a full list of changes, have a look at the <a href="http://prefbar.tuxfamily.org/help/newstuff.html#v5.1">changelog</a>
  </p>
  
  <div class="newsfoot">2010-06-04 - Manuel Reimer</div>
  <hr class="newssep"/>

  <h3 id="n2010-02-13"><b>Bugfix release PrefBar 5.0.2</b></h3>
  
  <p>
I've published PrefBar 5.0.2 as second (and hopefully last) bugfix release for PrefBar 5.0.
  </p>
  <p>
This primarly fixes bugs that only exist on the Mac OS 10 platform. As I don't have a Mac and so can't debug such stuff on my own, I depend on feedback of Mac users, in such cases. Thanks to anyone who helped me with fixing those bugs. Especially Arivald, who guided me into the right direction, when debugging the prefwindow issue, and Bob for helping me with testing my trunk builds.
  </p>
  
  <div class="newsfoot">2010-02-13 - Manuel Reimer</div>
  <hr class="newssep"/>

  <h3 id="n2010-01-30"><b>Bugfix release PrefBar 5.0.1</b></h3>
  
  <p>
I've published a bugfix release, fixing this bug: <a href="https://www.mozdev.org/bugs/show_bug.cgi?id=22344">Bug 22344</a>
  </p>
  
  <div class="newsfoot">2010-01-30 - Manuel Reimer</div>
  <hr class="newssep"/>

  <h3 id="n2010-01-28"><b>PrefBar 5.0 ready!</b></h3>
  
  <p>
After many hours of development, PrefBar 5.0 is finally ready for the end user.
  </p>
  <p>
The biggest change is, that I've dropped SeaMonkey 1.x support. This allowed to delete <b>many</b> old lines of code and, on the other side, finally allows me to use some new features of SeaMonkey 2.x and Firefox 3.x, I didn't use, so far, as they would have broken SeaMonkey 1.x support:
  </p>
  <ul>
<li>
  Separated Toolbar and Toolbar items. Made toolbar customizable and added toolbar items to toolbar palette. This change allows you to move PrefBar's buttons around to any toolbar, you like, using the browser built-in "customize toolbar" feature.
</li>
<li>
  Dropped PrefBar's built in "OSD message" support. Now, if you toggle a checkbox using a defined hotkey, the browser built in notification bar will notify the change to you.
</li>
<li>
  Dropped the built in "rename based" Flash toggle stuff. Only the better Flash toggle code, based on the built in plugin manager, is left. <b>For SeaMonkey 1.x users:</b> Be sure to enable Flash before upgrading to SeaMonkey 2.x with PrefBar 5.0. PrefBar 5.0 is not longer able to reenable a Flash plugin, which has been disabled in SeaMonkey 1.x.
</li>
  </ul>
  <p>
For a full list of changes, please have a look at the <a href="http://prefbar.tuxfamily.org/help/newstuff.html#v5.0">changelog</a>
  </p>
  <p>
Would be nice to get some feedback about what you think about the new features. If you still find bugs in this version, please file a bug or send a short bug report. Contact address: <a href="mailto:manuel.reimer@gmx.de">manuel.reimer@gmx.de</a>
  </p>
  
  <div class="newsfoot">2010-01-28 - Manuel Reimer</div>
  <hr class="newssep"/>

  <h3 id="n2010-01-23_2"><b>Atom Feed available</b></h3>
  
  <p>
SeaMonkey 2.0 came with a pretty nice feed reader, built into the Mail/News component, which I found to be pretty useful.
  </p>
  <p>
To also support feed readers, I added an Atom feed to the PrefBar homepage.
  </p>
  <p>
To subscribe to the Newsfeed, you just have to click the orange button on the right in your address bar and follow the instructions.
  </p>
  
  <div class="newsfoot">2010-01-23 - Manuel Reimer</div>
  <hr class="newssep"/>

  <h3 id="n2010-01-23"><b>PrefBar 5.0 RC1 available</b></h3>
  
  <p>
I've uploaded another "test version" for the upcoming PrefBar 5.0 release. It would be great, if as much people, as possible, could give this a try, so bugs, I didn't find, so far, can be fixed. Nearly any code line has been touched in the way from PrefBar 4.3.2 to this release, so there unfortunately is a good chance, something got broken in this process. If noone finds any bugs, a final version will be published next week.
  </p>
  <p>
The new test version is available <a href="http://prefbar.tuxfamily.org/installation.html#experimental">here</a>.
  </p>
  
  <div class="newsfoot">2010-01-23 - Manuel Reimer</div>
  <hr class="newssep"/>

  <h3 id="n2010-01-04"><b>InfoList button updated</b></h3>
  
  <p>
A new <a href="http://prefbar.tuxfamily.org/buttons.html#infolist">InfoList button</a> is available, which makes the button work on the current SeaMonkey trunk.
  </p>
  
  <div class="newsfoot">2010-01-04 - Manuel Reimer</div>
  <hr class="newssep"/>

  <h3 id="n2010-01-02"><b>Preview version for future PrefBar 5.0 ready to download!</b></h3>
  
  <p>
Now, as SeaMonkey 1.x is not longer supported by the SeaMonkey team, I decided to drop SeaMonkey 1.x support. This also means, I'm finally able to use all those nice new features, built into SeaMonkey 2.x and Firefox 3.x, I was unable to use, so far, as using those features would have broken SeaMonkey 1.x support.
  </p>
  <p>
The most important change is, that I've separated PrefBar in a customizable toolbar, which is displayed as usual and can be toggled using F8 (or the hotkey, you defined for this) and a "toolbaritem", which holds PrefBar's buttons. This separation allows you to move the PrefBar buttons to any place on any toolbar on SeaMonkey/Firefox, using the built-in toolbar customize mechanism. It also allows you to place foreign buttons, or Buttons, which come with SeaMonkey/Firefox itself, onto the PrefBar toolbar (and hide/show those buttons, together with PrefBar itself, using the F8 hotkey).
  </p>
  <p>
Another bigger change is the redesign of the PrefBar preference system, you use to edit the toolbar. In Firefox, it now has a more "Firefox like" design.
  </p>
  <p>
Please only use this alpha release on non-productive environments and please send me feedback about what you think about this release and about any bug you find. You may do this via Mail (manuel.reimer@gmx.de) or (even better) using our <a href="http://prefbar.tuxfamily.org/newsgroup.html">Newsgroup</a>
  </p>
  
  <div class="newsfoot">2010-01-02 - Manuel Reimer</div>
  <hr class="newssep"/>

  <h3 id="n2009-12-23"><b>Bugfix-Release PrefBar 4.3.2 available</b></h3>
  
  <p>
This release fixes a small bug in the Java checkbox, which caused the checkbox to fail, if the "Java Deployment Toolkit" plugin is installed.
  </p>
  <p>
If anything works well, this release has been notified to you by the Addon manager of SeaMonkey/Firefox. I hope this works...
  </p>
  
  <div class="newsfoot">2009-12-23 - Manuel Reimer</div>
  <hr class="newssep"/>

  <h3 id="n2009-12-09"><b>Bugfix-Release PrefBar 4.3.1 available</b></h3>
  
  <p>
This release is just a bugfix release, mostly for fixing several SeaMonkey 2.x related bugs. I've also enabled "automatic update" using the built-in addon-manager for this release, based on the file management mechanism, provided by mozdev.org. I didn't try it, but hopefully the next release will be notified to you by SeaMonkey/Firefox.
  </p>
  <p>
For a complete list of all bugs, fixed in this release, please have a look at the <a href="http://prefbar.tuxfamily.org/help/newstuff.html#v4.3.1">Changelog</a>
  </p>
  
  <div class="newsfoot">2009-12-09 - Manuel Reimer</div>
  <hr class="newssep"/>

  <h3 id="n2009-11-09"><b>PrefBar 4.3 ready, two buttons updated</b></h3>
  
  <p>
PrefBar 4.3 is available, now. The biggest change in this release is the cleaned up configuration dialog. Based on the idea "less is more", I dropped all the buttons between the lists and placed them to a context menu. Drag&amp;drop now is the only way to move the items around. Deleting items is done via context menu or via "Del" key and editing is done via doubleclick or via context menu, again.<br/>
You may have a look at the  <a href="http://prefbar.tuxfamily.org/help/newstuff.html#v4.3">Changelog</a> for a more detailled list of changes.
  </p>
  <p>
Another big change is, that PrefBar now officially works on <b>SeaMonkey 2.0</b>. It worked in the past, too, and a few people already used it there, but now I'm officially supporting SM 2.0, while I'll now start to fade out SeaMonkey 1.x support.
  </p>
  <p>
I've also uploaded new versions of two buttons. The <a href="http://prefbar.tuxfamily.org/buttons.html#infolist">Infolist button</a>, which had to be updated to support the addon manager, now available in SeaMonkey 2.0 (this also makes this button work in Firefox) and the <a href="http://prefbar.tuxfamily.org/buttons.html#mgbookmarks">Bookmarkmanager button</a> which needed a small fix to be able to open the bookmark manager in SeaMonkey 2.0.
  </p>
  
  <div class="newsfoot">2009-11-09 - Manuel Reimer</div>
  <hr class="newssep"/>

  <h3 id="n2009-10-05"><b>New version of Referer Spoof Menulist</b></h3>
  
  <p>
As Referer Spoof Menulist got broken by a change, I had to do, to get PrefBar to work in Firefox 3.5, I uploaded a new version of this button. The new version is available <a href="http://prefbar.tuxfamily.org/buttons.html#refererspoof">here</a>.
  </p>
  
  <div class="newsfoot">2009-10-05 - Manuel Reimer</div>
  <hr class="newssep"/>

  <h3 id="n2009-06-30"><b>PrefBar 4.2 available</b></h3>
  
  <p>
PrefBar 4.2 is available, now. Most important changes:
  </p>
  <ul>
<li>It's possible to add SOCKS proxies to the Proxylist</li>
<li>PrefBar 4.2 works with Firefox 3.5</li>
  </ul>
  <p>
You may have a look at the  <a href="help/newstuff.html#v4.2">Changelog</a> for more info.
  </p>
  
  <div class="newsfoot">2009-06-30 - Manuel Reimer</div>
  <hr class="newssep"/>

  <h3 id="n2009-03-10"><b>Several new buttons uploaded</b></h3>
  
  <p>
I've uploaded three new buttons, I've been working on. Please check them and tell me, if you have any problems.
  </p>
  <ul>
<li><a href="http://prefbar.tuxfamily.org/buttons.html#pagetojpeg">Page2Image Button</a><br/>
  This is next version of the old "Page2Jpeg" Button. It'll also save your currently visible page to one big image file, but lets you choose between JPEG and PNG for the output format.</li>
<li><a href="http://prefbar.tuxfamily.org/buttons.html#newwindows">New Windows Checkbox</a><br/>
  This, most probably, is the most important new button. Anything, it does, is to allow <b>you</b> to choose where to open new links, by disabling nearly all ways, a webmaster can use to cause your browser to open new windows.</li>
<li><a href="http://prefbar.tuxfamily.org/buttons.html#ebaynegs">eBayNegs Button</a><br/>
  If you have a eBay article page open in your current tab, then this button quickly opens a list of all neutral and negative feedbacks of the eBay member, selling this article.</li>
  </ul>
  
  <div class="newsfoot">2009-03-10 - Manuel Reimer</div>
  <hr class="newssep"/>

  <h3 id="nARCHIVE1"><b>New documentation area, first Howto uploaded</b></h3>
  
<p>
I've modified the "documentation" navigation entry, above, to have a "sub-navigation", to allow me to store even more documentation for end users, and in future even for developers.
</p>
<p>
So far, a new "Howtos"-area is placed there next to the "PrefBar Help", which always had been there.
</p>
<p>
The first Howto is one, which shows how checkboxes may be colored, depending on their switch state, using CSS.
</p>
  
  <div class="newsfoot">2008-12-12 - Manuel Reimer</div>
  <hr class="newssep"/>

  <h3 id="nARCHIVE2"><b>Uploaded new Button: Validate Buttons 1.0</b></h3>
  
<p>
A new button file to validate your pages is available <a href="buttons.html#validate">here</a>. It contains one button to validate HTML and one to validate CSS.
</p>
  
  <div class="newsfoot">2008-10-23 - Manuel Reimer</div>
  <hr class="newssep"/>

  <h3 id="nARCHIVE3"><b>Uploaded PrefBar 4.1.2, updated button "Font Reset Button"</b></h3>
  
<p>
I've uploaded a new PrefBar release which primarly fixes bugs with Firefox 3.0, like the non-working Font resize buttons and the corrupted PrefBar menu after customizing toolbars. It also fixes a bug which causes PrefBar to be corrupted if collapsed using the "grippy" on the left side of the toolbar, in SeaMonkey. You may have a look at the  <a href="help/newstuff.html#v4.1.2">Changelog</a> for more info.
</p>
<p>
If you don't use Firefox 3.0 or don't use grippies in SeaMonkey, then you most probably don't need this update!
</p>
<p>
I also updated the <a href="buttons.html#fontreset">Font Reset Button</a> to work with Firefox 3.0.
</p>
  
  <div class="newsfoot">2008-07-29 - Manuel Reimer</div>
  <hr class="newssep"/>

  <h3 id="nARCHIVE4"><b>Updated buttons "page2jpeg" and "refererspoof"</b></h3>
  
<p>
I've uploaded bugfix releases of two buttons:
</p>
<ul>
<li><a href="buttons.html#pagetojpeg">Page2Jpeg Button</a> placed copies of the big image files into the download manager database. See <a href="https://www.mozdev.org/bugs/show_bug.cgi?id=19454">Bug 19454</a>.</li>
<li><a href="buttons.html#refererspoof">Referer Spoof Menulist</a> failed and started to flood the error console as soon as the first browser window got closed</li>
</ul>
  
  <div class="newsfoot">2008-07-03 - Manuel Reimer</div>
  <hr class="newssep"/>

  <h3 id="nARCHIVE5"><b>Referer Spoof Menulist should work now</b></h3>
  
<p>
<a href="buttons.html#refererspoof">Referer Spoof Menulist 2.0</a> is online for a pretty long time now. It also has been downloaded several hundred times. The interesting about it: It couldn't work in PrefBar &lt; 4.1.1. There has been a bug in PrefBar that breaks initifunctions in extlists (<a href="https://www.mozdev.org/bugs/show_bug.cgi?id=19216">Bug 19216</a>). I myself had an older version running which doesn't use initfunctions and so I first got told about this bug via mail some weeks ago. So what did all the other people do? I'm always happy if someone gives feedback!
</p>
  
  <div class="newsfoot">2008-06-15 - Manuel Reimer</div>
  <hr class="newssep"/>

  <h3 id="nARCHIVE6"><b>PrefBar 4.1.1 published</b></h3>
  
<p>
PrefBar 4.1.1 now is online. It contains a security fix for SeaMonkey 1.x users, has a new checkbox under "options" to optional disable the update check and should work well with the upcoming Firefox 3.0. For more information have a look at the <a href="help/newstuff.html#v4.1.1">Changelog</a>. The installation link can be found on the <a href="installation.html">Installation page</a>
</p>
  
  <div class="newsfoot">2008-06-15 - Manuel Reimer</div>
  <hr class="newssep"/>

  <h3 id="nARCHIVE7"><b>PrefBar 4.1.1 RC 2 online</b></h3>
  
<p>
Just another release candidate in hope some testers help to find missing bugs to be able to fix before 4.1.1 gets released. Thanks for any help!<br/>
Download/Install: <a href="installation.html#experimental">PrefBar 4.1.1 RC 2</a>
</p>
  
  <div class="newsfoot">2008-06-02 - Manuel Reimer</div>
  <hr class="newssep"/>

  <h3 id="nARCHIVE8"><b>PrefBar 4.1.1 RC 1 ready for you to test</b></h3>
  
<p>
It would be nice if as much people as possible could give <a href="installation.html#experimental">PrefBar 4.1.1 RC 1</a> a try. This one fixes some bugs that got reported after PrefBar 4.1. Most of those are issues with Firefox 3.0 and as there is already a RC1 of Firefox 3.0, I think it's time to get a release which works well there.
</p>
<p>
Please test <b>NOW</b>. If you report your bugs after 4.1.1 is out, then it's too late to fix them!
</p>
  
  <div class="newsfoot">2008-05-24 - Manuel Reimer</div>
  <hr class="newssep"/>

  <h3 id="nARCHIVE9"><b>PrefBar 4.1 finished!</b></h3>
  
<p>
PrefBar 4.1 RC1 is online for several weeks now and I didn't get more bug reports, so it seems like it works for most people and is ready to be published. In PrefBar 4.1 several smaller bugs have been fixed and some small features have been added. To just name a few of them:
</p>
  <ul>
<li>The text in the hotkey editor fields now becomes red if the hotkey is already taken by another extension or the browser itself</li>
<li>The "Del" key now works for deleting buttons in the button editor</li>
<li>PrefBar 4.1 contains a simple update notifier which will tell you about future PrefBar updates and asks you if you like to visit the PrefBar homepage</li>
  </ul>
<p>
  <a href="installation.html">Download here</a>
</p>
  
  <div class="newsfoot">2008-05-04 - Manuel Reimer</div>
  <hr class="newssep"/>

  <h3 id="nARCHIVE10"><b>"Server Info Button" updated</b></h3>
  
<p>
Unfortunately I only tested my "Server Info Button" with one of the PrefBar 4.1 pre-finals and as I added some "PrefBar 4.1 only" features, the button didn't work for PrefBar 4.0.
</p>
<p>
I've fixed the button to also work with PrefBar 4.0, now and reuploaded the button. Anyone, who tried the old version without success, may give the button a second try, now.
</p>
<p>
Sorry for the mistake.
</p>
  
  <div class="newsfoot">2008-04-16 - Manuel Reimer</div>
  <hr class="newssep"/>

  <h3 id="nARCHIVE11"><b>PrefBar 4.1 RC 1 finished, new Button "Server Info Button"</b></h3>
  
<p>
This most probably is the last update before publishing PrefBar 4.1 final. I've added an update notifier into this version, which will tell you if there is a new update (after 4.1) available and fixed some minor bugs.
</p>
<p>
I've also uploaded a new button to the <a href="buttons.html">More Buttons</a> page. The "Server Info" button will fetch some information about the server, hosting your currently viewed page, like the installed server software, operating system, database, ...
</p>
  
  <div class="newsfoot">2008-04-13 - Manuel Reimer</div>
  <hr class="newssep"/>

  <h3 id="nARCHIVE12"><b>Beta 2 available</b></h3>
  
<p>
Just another Beta of 4.1 with some smaller bugs fixed. Available as always on the installation page
</p>
  
  <div class="newsfoot">2008-03-31 - Manuel Reimer</div>
  <hr class="newssep"/>

  <h3 id="nARCHIVE13"><b>Uploaded PrefBar 4.1 Beta</b></h3>
  
<p>
I've uploaded a first beta of the upcoming PrefBar 4.1. It would be nice if as much people as possible could give this version a try and file any bug they find, so I'm able to fix them before publishing PrefBar 4.1 in a few days. The new version may be downloaded <a href="installation.html#experimental">here</a>.
</p>
  
  <div class="newsfoot">2008-03-24 - Manuel Reimer</div>
  <hr class="newssep"/>

  <h3 id="nARCHIVE14"><b>Updated Referer Spoof Menulist and Text URL button</b></h3>
  
<p>
Two buttons on the <a href="buttons.html">More Buttons</a> page have been updated:
</p>
<p>
<i>Referer Spoof Menulist</i><br/>
A new Version (2.0) has been updated, which uses the "initfunction" feature, which has been added with PrefBar 4.0. The old Referer Spoof Menulist just abused the "getfunction" for initializing, which doesn't work well, if you, for example, place the menulist to a submenu on PrefBar. In this case, getfunction will be called first, if you open this submenu, but initfunction will be called immediately after browser startup.
</p>
<p>
<i>Text URL button</i><br/>
In some situations, the selected URL hasn't been detected. This has been fixed in the new version (1.1).
</p>
  
  <div class="newsfoot">2008-03-13 - Manuel Reimer</div>
  <hr class="newssep"/>

  <h3 id="nARCHIVE15"><b>New buttons: Page2Jpeg and UnPopup</b></h3>
  
<p>
I've uploaded two new buttons for you, to import into PrefBar. The first will save the currently viewed page to an image file and the second turns popup windows back into real browser windows. Visit the <a href="buttons.html">More Buttons</a> page for more info.
</p>
  
  <div class="newsfoot">2008-02-15 - Manuel Reimer</div>
  <hr class="newssep"/>

  <h3 id="nARCHIVE16"><b>Get PrefBar 4.0 now! Some new buttons uploaded</b></h3>
  
<p>
The new PrefBar (Version 4.0) is finished now.
</p>
<p>
Now it's possible to import buttons with just one click! Just visit the <a href="buttons.html">More buttons</a> site and click "Import" for those buttons, you like to have. And, of course, send me the buttons, you created on your own, so I'm able to add them to this page!
</p>
<p>
A second big feature are the submenus, which allow to group buttons and so to save space on your PrefBar.
</p>
<p>
For a list of all features: Have a look at the <a href="help/newstuff.html#v4.0">Changelog</a>
</p>
<p>
You'll also find some new buttons for download. Just <a href="buttons.html">have a look</a> on your own, to decide if something is useful for you.
</p>
  
  <div class="newsfoot">2007-07-10 - Manuel Reimer</div>
  <hr class="newssep"/>

  <h3 id="nARCHIVE17"><b>PrefBar 3.4.1 now published, some new buttons uploaded</b></h3>
  
<p>
And finally its done... This is just a bugfix release, which fixes several smaller bugs and this silly "Hotkey disable" bug, which made the browser unusable, if the "F8" hotkey is disabled. You'll find the new version on the <a href="installation.html">installation page</a>.
</p>
<p>
I've also uploaded some more buttons. David E. Ross was so kind to send me all his buttons and I've uploaded some of my buttons, too. Have a look at the <a href="buttons.html">More buttons</a> site!
</p>
  
  <div class="newsfoot">2007-07-10 - Manuel Reimer</div>
  <hr class="newssep"/>

  <h3 id="nARCHIVE18"><b>New Button "Refererspoof", PrefBar 3.4.1 Beta published!</b></h3>
  
<p>
I've published a beta version for PrefBar 3.4.1. This version will fix some smaller bugs in 3.4, like the disabling of the "hide/unhide" hotkey, which may cause the browser to be unusable.
</p>
<p>
I also want to introduce a new site: <a href="buttons.html">More buttons</a>.
</p>
<p>
I'll add buttons there, I currently don't want to add to PrefBar by default. The first button, you'll find there, is a button, which allows to modify the Referer, sent to websites.
</p>
  
  <div class="newsfoot">2007-06-22 - Manuel Reimer</div>
  <hr class="newssep"/>

  <h3 id="nARCHIVE19"><b>PrefBar 3.4 published!</b></h3>
  
<p>
Finally, PrefBar 3.4 seems to be ready. Most of the bugs in bugzilla are fixed now and some new features have been added. To just name the two biggest ones:
</p>
<ul>
  <li> <b>Hotkey support</b>, which enables to set a hotkey for buttons and links!</li>
  <li> <b>Tab dependent checkboxes</b>, which makes it possible to toggle Javascript, Images and Plugins for the currently displayed tab/window</li>
</ul>
<p>
All the smaller changes are listed <a href="help/newstuff.html">here</a>.
</p>
<p>
The new version is, as always, available on the <a href="installation.html">installation page</a>
</p>
  
  <div class="newsfoot">2007-05-14 - Manuel Reimer</div>
  <hr class="newssep"/>

  <h3 id="nARCHIVE20"><b>PrefBar 3.4 RC1 uploaded</b></h3>
  
<p>
I've uploaded the release candidate for PrefBar 3.4 now. If noone finds major bugs, this will get the final release of PrefBar 3.4. In this RC1 the flash checkbox was improved, again and hotkey support has been modified to work without problems in all current SeaMonkey and Firefox versions!
</p>
  
  <div class="newsfoot">2007-05-09 - Manuel Reimer</div>
  <hr class="newssep"/>

  <h3 id="nARCHIVE21"><b>PrefBar 3.4 beta 2 uploaded</b></h3>
  
<p>
I've uploaded a second beta of <a href="installation.html#experimental">PrefBar 3.4</a> today.
</p>
<p>
I hope there will be some testers, who may help me with testing the new features. This new beta has <b>hotkey</b> support. You may define hotkeys for Buttons and Links and use them inside your browser window.
</p>
<p>
In SeaMonkey the hotkeys are updated immediately if you change them. On Firefox the hotkeys will only affect new windows! This is a limitation in Firefox. This problem will not longer exist in Firefox 3.x.
</p>
  
  <div class="newsfoot">2007-04-09 - Manuel Reimer</div>
  <hr class="newssep"/>

  <h3 id="nARCHIVE22"><b>PrefBar 3.4 beta uploaded</b></h3>
  
<p>
I've uploaded a beta of <a href="installation.html#experimental">PrefBar 3.4</a> today. This is only for testers!!! You aren't able to go back to PrefBar 3.3.4 as soon as 3.4 is installed, as PrefBar 3.4 will convert your button database to a new format! Create a test profile to use this beta version!
</p>
<p>
I also want to inform all PrefBar users, that PrefBar 3.4 will be the first PrefBar, where <b>Mozilla Suite is <a href="mozillasupportends.html">not longer supported</a></b>!
</p>
<p>
<small style="color:#a9a9a9;">edit 2007-05-09: moved information about Mozilla suite to separate page</small>
</p>
  
  <div class="newsfoot">2007-03-18 - Manuel Reimer</div>
  <hr class="newssep"/>

  <h3 id="nARCHIVE23"><b>PrefBar 3.3.4 is out now</b></h3>
  
<p>
PrefBar 3.3.4 has been published today. The new PrefBar, again, tries to fix several problems with the flash checkbox. It also has a modified "Restore Tab" button, which will use the built-in "Restore Tab"-feature of Firefox 2.0. This means, that the PrefBar-built-in backend now is exclusively for SeaMonkey.
</p>
  
  <div class="newsfoot">2006-11-30 - Manuel Reimer</div>
  <hr class="newssep"/>

  <h3 id="nARCHIVE24"><b>Page redesigned, PrefBar 3.3.3 released</b></h3>
  
<p>
Minor redesign of page. Now the news section is much bigger and so I'm able to write more than just a line for each release. The Documentation is now linked in the main navigation and the old versions and experimental builds have been moved to the installation page.
</p>
<p>
I've also released PrefBar 3.3.3. Sorry for the mistake, but I just missed to update the version numbers in 3.3.2. If you already have installed PrefBar 3.3.2, then there is no reason to install 3.3.3 if you don't need the correct version numbers in the installer or extension manager. I'll now create a checklist for future releases in hope I'll not miss something again.
</p>
<p>
The new version is, as always, available on the <a href="installation.html">installation page</a>
</p>

  <div class="newsfoot">2006-11-02 - Manuel Reimer</div>
  <hr class="newssep"/>
