<p>
  Sometimes it may be useful to be able to change the color of the text labels on the PrefBar button group. In the following we will change the color to "gray" but you may use any color you like.
</p>

<ul>
  <li>
    <p>
      At first we need the location where we may store a "userChrome.css" file. We'll need it for the CSS hack, we need to chang text colors. The file has to be placed into the subdirectory "chrome" of your profile directory. Mozillazine has instructions on how to find your profile:
    </p>
    <p>
      <a href="[http://kb.mozillazine.org/Profile_folder](view-source:http://kb.mozillazine.org/Profile_folder)">http://kb.mozillazine.org/Profile_folder</a>
    </p>
    <p>
      In the right directory, you may already find a "userChrome-example.css". If you have it, then it's the right directory to create a new file, named "userChrome.css" and open it in the editor of your choice.
    </p>
  </li>

  <li>
    <p>
      Now, as we have an open editor with our "userChrome.css" file, we can go on with adding the CSS, we need:
    </p>
    <pre>
#prefbar-buttons toolbaritem > *,
#prefbar-buttons .toolbarbutton-text,
#prefbar-buttons description
{
  color: gray !important;
}
    </pre>
  </li>

  <li>
    <p>
      If you've added the CSS information to userChrome.css, then save the file and restart SeaMonkey/Firefox for the changes to take affect.
    </p>
  </li>
</ul>