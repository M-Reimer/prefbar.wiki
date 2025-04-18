<p>Again, as in other HOWTOs, we use userChrome.css to change PrefBar items appearance.</p>

<p>Suppose we want PrefBar buttons to look as toolbar buttons with pictures on them, instead of text labels. This is how we do it:</p>

<ul>
<li>first, we get some icons of appropriate size and place them next to userChrome.css</li>
<li>next, we create a css rule for each button to use an icon as non-repeating background, while making the text disappear by changing its colour to transparent</li>
<li>using <code>:active</code> pseudo-class, we can use different icons for normal and pushed ('active') button states</li>
<li>for checkboxes, we can hide checkbox itself and use different icons as indicator of checked state</li>
</ul>

<p>More detailed discussion with examples follows.</p>

<ol>
<li><a href="#icons">Getting and setting icons</a></li>
<li><a href="#hiding">Hiding text and using icons as background</a></li>
<li><a href="#checkboxes">Hiding checkboxen and using <code>[checked="true"]</code> to show state</a></li>
<li><a href="#noicons">Hiding checkboxen just to save space, using label color as indicator, without any icons</a></li>
</ol>

<h3 id="icons">Getting and setting icons</h3>

<p>Of course, to show some pictures we need first to have these pictures. There are many free-to-use icons around the internet, including huge iconsets like <a href="http://www.p.yusukekamiyamane.com/">Fugue</a>, which all come in handy 16x16 PNG format. If we need to resize or somehow change an icon, there are also many tools and services available. We can just use <a href="https://imagemagick.org/">ImageMagick</a> command-line tools, say, to convert colored picture into grayed, the following command line would go:</p>

<pre><code>convert picture.png -colorspace gray picture-gray.png
</code></pre>

<p>In fact, sometimes grayscale picture turns out too dark or too light, so it's useful also to change its gamma trying various values between 0.5 and 2.0, say:</p>

<pre><code>convert picture.png -colorspace gray -gamma 1.5 picture-gray.png
</code></pre>

<p>So suppose we prepared our icons, 16x16 png files, now it's handy to put them either in the same directory where userChrome.css resides (i.e. <code>&lt;profile-dir&gt;/chrome</code>), or, to avoid mess, into a subdirectory of it, e.g. <code>&lt;profile-dir&gt;/chrome/icons</code>. </p>

<h3 id="hiding">Hiding text and using icons as background</h3>

<p>Ok now, suppose we want PrefBar button for saving files, <code>Save</code>, to be represented by <code>diskette.png</code> icon which we have put into <code>icons</code> subdirectory. Element name for PrefBar buttons is <code>toolbarbutton</code>, and to find its Id we Right-click->Edit the button and see the Id which appears in this case to be "savepage".  So the full selector would be </p>

<pre><code>#prefbar-buttons toolbarbutton[id$="savepage"]
</code></pre>

<p>Now, we redefine text colour for the element to be transparent, and define the background to use our icon, centered and non-repeating, so the whole rule is</p>

<pre><code>#prefbar-buttons toolbarbutton[id$="savepage"] {
    color: rgba(0,0,0,0) !important;
    background: url('icons/diskette.png') center no-repeat;
}
</code></pre>

<p>(Note that for brevity we can omit '!important' for background, as it seems that it's not defined by default so no conflict expected; you can add it, nevertheless, just to be on safe side.)</p>

<p>You can restart Firefox now, and hopefully you will see diskette picture on <code>Save</code> button, instead of text. </p>

<p>Howerer, the button is still wide, as wide as to accomodate the label <code>Save</code>, which is still present, though invisible. The easiest way to deal with this is to change label to something shorter, yet still distinguishable    , 2 or 3 letter long, say, <code>Sav</code>. For example, we can use <code>xCa</code> for <code>ClearCache</code> and <code>xCo</code> for <code>ClearCookies</code>.</p>

<p>Well, that's mostly all for it, but I'll describe a couple more of tweaks. </p>

<p>What if we want our button to use different icon while in pushed state? Easy, we add another rule with <code>:active</code> selector to use different icon, like this:</p>

<pre><code>#prefbar-buttons toolbarbutton[id$="clearcookies"]:active {
    background: url('icons/cookies-x-gray.png') center no-repeat;
}
</code></pre>

<p>What if we want our button to have both icon and text label? We have to reserve some space for our picture, so we need some blank space characters, 5 or 6, to text label. It would look like "&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ClearCache" (or "ClearCache&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;" if you want the icon to be on right side). Then use <code>left</code> (or <code>right</code>) instead of <code>center</code> in our rule:</p>

<pre><code>#prefbar-buttons toolbarbutton[id$="clearallcache"] {
    background: url('icons/drawer-x.png') left no-repeat;
}
</code></pre>

<p>To use pictures with checkboxes (for switching elements like images, flash, javascript etc.), use <code>checkbox</code> instead of  <code>toolbarbutton</code>.</p>

<h3 id="checkboxes">Hiding checkboxen and using <code>[checked="true"]</code> to show state</h3>

<p>To save space, we may want to hide the checkbox itself from <code>checkbox</code> element. Using DOM inspector, we can find out that the checkbox itself is represented by box with  <code>.checkbox-check</code> class, so it's the selector for, say, <code>images</code> element is</p>

<pre><code>#prefbar-buttons checkbox[id$="images"] .checkbox-check
</code></pre>

<p>Thus, hiding rule for several checkboxes would be</p>

<pre><code>#prefbar-buttons checkbox[id$="images"] .checkbox-check,
#prefbar-buttons checkbox[id$="Flash"] .checkbox-check,
#prefbar-buttons checkbox[id$="javascript"] .checkbox-check {
  display:none;
}
</code></pre>

<p>As long as we have assosiated labels available, checkboxes, though invisible, still can be switched on/off.</p>

<p>Ok, now we need to define different icons for 'On' and 'Off' states.  It goes like this:</p>

<pre><code>#prefbar-buttons checkbox[id$="images"] {
    color: rgba(0,0,0,0);
    background: url('icons/photos-gray.png') center no-repeat;
}
#prefbar-buttons checkbox[id$="images"][checked="true"] {
    background: url('icons/photos.png') center no-repeat;
}
</code></pre>

<p>Same for other buttons. Done.</p>

<h3 id="noicons">Hiding checkboxen just to save space and using label color as indicator, without any icons</h3>

<p>As we learned from this <a href="How-to-Highlight-a-checkbox-in-red,-if-it's-checked%3F">HOWTO</a>, we can change colour and background while in checked state. Thus, we don't need checkboxes, label colour will indicate on/off state. We can hide checkboxes and use some well-distinguishing colour and background, e.g. gray for <code>Off</code> state and yellow-on-red for <code>On</code>, this way:</p>

<pre><code>#prefbar-buttons checkbox[id$="javascript"] .checkbox-check {
  display:none;
}

#prefbar-buttons checkbox[id$="javascript"] {
  color: gray; font-weight: bold;
}

#prefbar-buttons checkbox[id$="javascript"][checked="true"] {
  background-color: rgba(200,00,00,0.7);
  color: yellow;
}
</code></pre>

<p>Again, as was said above, while by default <code>!important</code> isn't needed, if you use some non-default theme, you may need to add it, or just add it anyway for safety. </p>

<p>I hope this should work on most Firefoxen when PrefBar works.</p>

<p>This howto has been written by Yan Li. Thanks for sharing!</p>