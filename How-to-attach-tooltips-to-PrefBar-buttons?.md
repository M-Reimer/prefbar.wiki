<p>Suppose you added Cookies checkbox to PrefBar and, to save space, labeled it just <code>C</code>. If you don't use it often, you would forgot what <code>C</code> stands for, is it <code>Cookies</code> or is it <code>Colours</code>? A tooltip would be of great use here.</p>

<p>Maybe PrefBar will support tooltips in future releases, but so far, as a workaround, we can emulate them using technique described <a href="How-to-Highlight-a-checkbox-in-red,-if-it's-checked%3F">here</a> and <a href="How-to-change-color-of-button-labels%3F">here</a>, changing PrefBar appearance via userChrome.css.</p>

<p>While in general CSS sucks (well known fact), in most cases we can use some trickery and adhockery to achieve our purposes. This time, we use <code>:after</code> pseudo-element as a container for our tooltip and <code>:hover</code> pseudo-class to make it show up on mouse over.</p>

<p>First, we create this rule for PrefBar's buttons and checkboxes, describing the tooltips:</p>

<pre><code>#prefbar-buttons checkbox:hover:before,
#prefbar-buttons toolbarbutton:hover:before {
    position:fixed; z-index:999;
    padding: 0 4px 0 4px;
    margin: 1ex 0 0 0;
    font-weight: normal;
    background-color:khaki; color:black;
    border:1px solid gray;
}
</code></pre>

<p>Next, for each element that we want to have a tooltip, we define the tooltip's content, like this:</p>

<pre><code>#prefbar-buttons checkbox[id$="fonts"]:hover:before {
    content: "Fonts On/Off";
}
#prefbar-buttons toolbarbutton[id$="clearcookies"]:hover:before {
    content: "Clear All Cookies";
}
#prefbar-buttons toolbarbutton[id$="clearallcache"]:hover:before {
    content: "Clear All Cache";
}
#prefbar-buttons checkbox[id$="images"]:hover:before {
    content: "Images On/Off";
}
#prefbar-buttons toolbarbutton[id$="savepage"]:hover:before {
    content: "Save Page";
}
</code></pre>

<p>To learn an element Id, right-click the element on PrefBar, choose <code>Edit button...</code> from pop-up, and you'll see the Id.</p>

<p>If we want to use different tooltips for checked and non-checked state of a checkbox, we have to create two rules for each element, this way (order is important):</p>

<pre><code>#prefbar-buttons checkbox[id$="javascript"]:hover:before {
    content: "Javascript is Off";
}
#prefbar-buttons checkbox[id$="javascript"][checked="true"]:hover:before {
    content: "Javascript is On";
}
</code></pre>

<p>Well, that's all. You can use different size or colors, but I'm afraid more advanced design would be too cumbersome to be worth it.</p>

<p>I only tested it with Classic Theme Restorer theme, so your way may vary.</p>

<p>Next time: How to use icons instead of text labels on PrefBar buttons.</p>

<p>This howto has been written by Yan Li. Thanks for sharing!</p>