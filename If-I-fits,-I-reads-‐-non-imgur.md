```css

html {
  --ink: #3b3024;
  --faded: #5c4f36;
  --shade: #d8cd9f;
  --paper: #ffffff;
  --board: #d8cd9f;
  --board-light: #ece6cb;
  --tape: #efe9d2;
  --red: #6b4f1d;
}
html { background-color: var(--paper); }
html body, html body.javascript { background-color: var(--paper); background-image: linear-gradient(rgba(255, 255, 255, 0.55), rgba(255, 255, 255, 0.55)), url(https://i.postimg.cc/D03FXtH7/grain.png); background-size: 400px 400px; color: var(--ink); }
#outer.wrapper { float: none; display: flow-root; position: relative; right: 0; width: auto; background: none; box-shadow: none; color: var(--ink); font-family: "Palatino Linotype", Palatino, "Book Antiqua", "URW Palladio L", serif; }
#outer .wrapper:not(:where(#chapters .userstuff *)) { box-shadow: none; }
#outer a:not(:where(#chapters .userstuff *)), #outer a:link:not(:where(#chapters .userstuff *)), #outer a:visited:not(:where(#chapters .userstuff *)), #outer a:hover:not(:where(#chapters .userstuff *)) { border: none; color: var(--ink); text-decoration: none; }
#outer a:focus, #outer button:focus, #outer input:focus, #outer select:focus, #outer textarea:focus, #modal a:focus, #tos_prompt button:focus { outline: 3px solid var(--red); outline-offset: 2px; }
#outer .landmark a:focus { outline: none; }
#outer abbr { border: none; text-decoration: none; }
#outer ul#skiplinks { position: absolute; left: 0; top: 0; }
#outer ul#skiplinks a:focus { position: absolute; z-index: 99; left: 8px; top: 8px; height: auto; padding: 10px 16px; background: var(--ink); color: var(--paper); font-size: 16px; line-height: 1.3; opacity: 1; white-space: nowrap; }
#outer #javascript-warning { margin: 0; padding: 10px 4vw; background: var(--tape); font-size: 15px; }
#outer #header .primary > li > a, #outer #header h2.collections, #outer #main h2.heading, #outer #main h3.heading, #outer #main legend, #outer #main .listbox > .heading, #outer #main form.filters h4.heading, #outer #main form.filters .submit input, #outer #main input[type="submit"], #outer #main .submit button, #outer #main .submit input, #outer #workskin h2.title, #outer #workskin .chapter h3.title, #outer #main #kudo_submit, #outer #main #add_comment h4.heading, #outer #footer .heading, #outer #footer > ul:after, #outer #main .required-tags span:before, #outer #main .primary.header h2, #outer #main .splash h2, #outer #main .splash h3, #outer #main .alphabet.actions a, #outer #main .caution:not(:where(#chapters .userstuff *)):before, #outer #main li.mystery.blurb:after, #modal h2, #modal h3, #tos_prompt .heading, #tos_prompt .submit button, #tos_prompt .submit input { font-family: "Palatino Linotype", Palatino, "Book Antiqua", "URW Palladio L", serif; font-weight: 400; }
#outer #header:after, #outer #header .menu a, #outer #main li.blurb h4.heading a:first-of-type, #outer #main li.blurb .datetime, #outer #main dl.stats dd, #outer #main ol.pagination a, #outer #main ol.pagination span, #outer #main dl.meta > dd, #outer #workskin h3.byline, #outer #main li.comment h4.byline, #outer #main input[type="text"], #outer #main input[type="password"], #outer #main input[type="email"], #outer #main input[type="url"], #outer #main input[type="number"], #outer #main input[type="search"], #outer #main input.text, #outer #main select, #outer #main textarea, #outer #header #search .text, #outer #small_login input, #outer #main li.added.tag, #outer .autocomplete .dropdown, #outer #main td:not(:where(#chapters .userstuff *)), #outer #main .datetime:not(:where(#chapters .userstuff *)), #outer #main .notice:not(:where(#chapters .userstuff *)), #outer #main .flash:not(:where(#chapters .userstuff *)), #outer #main .caution:not(:where(#chapters .userstuff *)), #outer #main .error:not(:where(#chapters .userstuff *)) { font-family: "Palatino Linotype", Palatino, "Book Antiqua", "URW Palladio L", serif; }
#outer #main .userstuff, #modal .userstuff { font-family: Georgia, "Times New Roman", serif; }
#outer #header { position: relative; z-index: 30; display: flex; flex-wrap: wrap; align-items: stretch; justify-content: center; box-sizing: border-box; margin: 0 auto; background: none; font-size: 1em; }
#outer #header .logo, #outer #header .tip, #outer #greeting p.icon { display: none; }
#outer #greeting, #outer #header #login { order: 0; flex: 1 1 100%; float: none; position: relative; z-index: 60; padding: 0; background: none; text-align: right; }
#outer #greeting .user, #outer #header #login .user { display: flex; flex-wrap: wrap; justify-content: flex-end; float: none; margin: 0; padding: 0; position: static; }
#outer #greeting .user > li { position: relative; float: none; margin: 0; }
#outer #greeting .user > li > a, #outer #header #login .user a { display: block; height: auto; padding: 9px 11px 8px; background: none; border-radius: 0; color: var(--ink); line-height: 1.3; }
#outer #greeting .user > li > a:hover, #outer #greeting .user > li > a:focus, #outer #greeting .open > a, #outer #header #login .user a:hover, #outer #header #login .open a { background: none; box-shadow: none; text-decoration: underline; text-decoration-thickness: 2px; text-underline-offset: 4px; }
#outer #header:before { content: ""; order: 2; position: relative; z-index: 1; box-sizing: border-box; outline-offset: -3px; }
#outer #header h1.heading { order: 1; float: none; display: flex; margin: 0; padding: 0; }
#outer #header h1.heading a { flex: 1 1 100%; box-sizing: border-box; display: block; color: rgba(0, 0, 0, 0); font-size: 0; line-height: 0; transform: skewY(4deg); transform-origin: 100% 50%; }
#outer #header h1.heading span { font-size: 0; color: rgba(0, 0, 0, 0); }
#outer #header > nav:last-of-type { order: 3; display: flex; }
#outer #header .primary { box-sizing: border-box; flex: 1 1 100%; float: none; display: flex; flex-wrap: wrap; align-content: center; min-width: 0; width: auto; margin: 0; box-shadow: none; transform: skewY(-4deg); transform-origin: 0 50%; }
#outer #header .primary > li, #outer #header .primary > li:first-of-type { position: relative; float: none; flex: 1 1 42%; margin: 0; padding: 0; text-align: left; }
#outer #header .primary > li > a { display: inline-block; height: auto; line-height: 1.1; background-color: rgba(0, 0, 0, 0); background-size: 512px 512px, 100% 100%; }
#outer #header .primary > li > a:hover, #outer #header .primary > li > a:focus, #outer #header .primary > li.dropdown:hover > a, #outer #header .primary > li.open > a { background-color: rgba(0, 0, 0, 0); box-shadow: none; text-decoration: none; }
#outer #header .primary > li.search { flex: 1 1 100%; float: none; min-width: 0; }
#outer #header #search, #outer #header #search fieldset { display: block; float: none; clear: none; position: static; width: auto; margin: 0; padding: 0; background: none; border: none; box-shadow: none; font-size: 1em; }
#outer #header #search p { display: flex; margin: 0; padding: 0; }
#outer #header #search .submit { display: block; float: none; margin: 0; padding: 0; }
#outer #header #search .text { flex: 1 1 80px; width: auto; min-width: 0; box-sizing: border-box; margin: 0; padding: 3px 10px; background: none; border: none; border-radius: 0; box-shadow: none; color: var(--ink); }
#outer #header #search .button { box-sizing: border-box; margin: 0; padding: 0 13px; border: none; border-radius: 0; box-shadow: none; cursor: pointer; }
#outer #header #search .button:hover, #outer #header #search .button:focus { background: var(--red); }
#outer #header:after { content: "if I fits, I reads"; order: 5; position: relative; z-index: -1; box-sizing: border-box; color: var(--ink); line-height: 1.2; text-align: center; white-space: nowrap; transform: skewX(10deg); transform-origin: 50% 0; }
#outer #header .clear { order: 6; display: block; flex: 0 0 auto; clear: none; height: 0; padding: 0; overflow: hidden; }
#outer #header .menu { box-sizing: border-box; width: 224px; margin: 0; padding: 7px 0; box-shadow: none; filter: none; text-align: left; }
#outer #header .primary .menu { left: 0; right: auto; top: 100%; transform: skewY(4deg); transform-origin: 0 0; }
#outer #header .primary > li:nth-of-type(even) .menu { left: auto; right: 0; transform-origin: 100% 0; }
#outer #greeting .menu { left: auto; right: 0; top: 100%; }
#outer #header .menu li { display: block; float: none; margin: 0; padding: 0; border: none; }
#outer #header .menu li a, #outer #header .primary .menu a, #outer #greeting .menu a { display: block; height: auto; padding: 8px 15px; background: none; border-radius: 0; color: var(--ink); line-height: 1.3; white-space: normal; text-decoration: none; }
#outer #header .menu li a:hover, #outer #header .menu li a:focus { background: var(--ink); }
#outer #header .dropdown:focus-within .menu { display: block; }
#outer #small_login { box-sizing: border-box; right: 0; left: auto; top: 100%; width: 300px; max-width: 95vw; margin: 0; padding: 18px; text-align: left; filter: none; z-index: 70; }
#outer #small_login form { margin: 0; }
#outer #small_login dl { display: block; margin: 0; }
#outer #small_login dt { float: none; width: auto; min-width: 0; padding: 0 0 3px; border: none; }
#outer #small_login dd { float: none; width: auto; margin: 0 0 12px; }
#outer #small_login input[type="text"], #outer #small_login input[type="password"] { display: block; box-sizing: border-box; width: 100%; height: 38px; margin: 0; padding: 4px 10px; background: var(--paper); border-radius: 0; box-shadow: none; color: var(--ink); }
#outer #small_login p.submit { display: flex; align-items: center; justify-content: space-between; margin: 0; padding: 0; border: none; }
#outer #small_login label.action { height: auto; padding: 0; background: none; border: none; box-shadow: none; color: var(--ink); }
#outer #small_login input[type="submit"] { height: auto; background: var(--ink); border: none; border-radius: 0; cursor: pointer; }
#outer #small_login input[type="submit"]:hover { background: var(--red); }
#outer #small_login .footnote { float: none; margin: 12px 0 0; padding: 10px 0 0; }
#outer #small_login .footnote li { float: none; display: block; padding: 0; }
#outer #small_login .footnote a { height: auto; padding: 4px 0; text-decoration: underline; white-space: normal; }
#outer #header h2.collections { order: 7; flex: 1 1 100%; margin: 22px 0 0; color: var(--ink); line-height: 1.15; text-shadow: none; }
#outer .announcement:not(:where(#chapters .userstuff *)) { position: relative; max-width: 1200px; margin: 26px auto 0; padding: 0 4vw; }
#outer .announcement .userstuff { margin: 0; border: none; color: var(--ink); line-height: 1.5; }
#outer .announcement .userstuff p { margin: 0 0 6px; }
#outer .announcement .userstuff a { color: var(--ink); text-decoration: underline; }
#outer .announcement p.submit { position: absolute; top: 8px; right: 5vw; bottom: auto; margin: 0; }
#outer .announcement .action { height: auto; padding: 2px 9px 4px; border: none; border-radius: 0; box-shadow: none; font-size: 20px; line-height: 1.2; cursor: pointer; }
#outer #proxy-notice { background: var(--tape); border: none; color: var(--ink); }
#outer #inner { display: flex; flex-wrap: wrap; align-items: flex-start; justify-content: center; max-width: 1400px; margin: 0 auto; box-shadow: none; }
#outer #main, #outer #main.dashboard { position: relative; flex: 999 1 600px; float: none; box-sizing: border-box; min-width: 0; width: auto; max-width: 1240px; margin: 0; padding: 30px 4% 60px; background: none; }
#outer #main h2.heading { display: block; float: none; clear: none; border: none; color: var(--ink); word-break: normal; }
#outer #main h3.heading { margin: 26px 0 8px; border: none; color: var(--ink); line-height: 1.15; word-break: normal; }
#outer #main h4:not(:where(#chapters .userstuff *)), #outer #main h5:not(:where(#chapters .userstuff *)), #outer #main h6:not(:where(#chapters .userstuff *)) { border: none; color: var(--ink); font-family: inherit; }
#outer #main h2.landmark, #outer #main h3.landmark, #outer #main h4.landmark:not(:where(#chapters .userstuff *)), #outer #main h5.landmark, #outer #main h6.landmark, #outer #main .landmark:not(:where(#chapters .userstuff *)) { margin: 0; font-size: 0; line-height: 0; }
#outer #main h2.heading a.tag { border: none; background: none; color: var(--red); line-height: 1.12; }
#outer #main h2.heading a:hover, #outer #main h3.heading a:hover { background: none; color: var(--red); text-decoration: underline; text-decoration-thickness: 3px; text-underline-offset: 5px; }
#outer #main > p a, #outer #main > .userstuff a, #outer #main .note a, #outer #main .notes a, #outer #main .message a { text-decoration: underline; text-underline-offset: 3px; }
#outer #main a:hover:not(:where(#chapters .userstuff *)) { color: var(--red); }
#outer #main hr:not(:where(#chapters .userstuff *)) { height: 0; border: none; border-top: 0 solid var(--ink); }
#outer #main .clear:not(:where(#chapters .userstuff *)) { display: none; }
#outer #main .actions:not(:where(#chapters .userstuff *)), #outer #main ul.actions:not(:where(#chapters .userstuff *)), #outer #main ol.actions:not(:where(#chapters .userstuff *)), #outer #main p.actions:not(:where(#chapters .userstuff *)), #outer #main span.actions:not(:where(#chapters .userstuff *)), #outer #main dd.actions, #outer #main div.actions:not(:where(#chapters .userstuff *)) { float: none; padding: 0; text-align: left; }
#outer #main ul.navigation:not(:where(#chapters .userstuff *)), #outer #main ul.work.navigation, #outer #main .navigation.actions.module { float: none; clear: none; margin: 0 0 18px -12px; }
#outer #main .navigation.actions.module > ul { margin: 0; }
#outer #main .actions > li:not(.hidden) { display: inline-block; position: relative; margin: 0; padding: 0; }
#outer #main .actions a:not(.hidden), #outer #main .actions a:link:not(.hidden), #outer #main .actions a:visited:not(.hidden), #outer #main .action:not(.hidden):not(:where(#chapters .userstuff *)), #outer #main .actions span.current, #outer #main .actions button:not(.hidden), #outer #main .actions input[type="submit"], #outer #main .actions label { display: inline-block; box-sizing: border-box; height: auto; margin: 0; padding: 7px 12px; background-color: rgba(0, 0, 0, 0); background-image: none; border: none; border-radius: 0; box-shadow: none; color: var(--ink); font-family: "Palatino Linotype", Palatino, "Book Antiqua", "URW Palladio L", serif; font-size: 15px; font-weight: 400; line-height: 1.3; letter-spacing: 0; text-align: left; text-transform: none; vertical-align: baseline; white-space: normal; cursor: pointer; }
#outer #main .actions a:hover, #outer #main .actions a:focus, #outer #main .actions a:visited:hover, #outer #main .action:hover:not(:where(#chapters .userstuff *)), #outer #main .actions button:hover, #outer #main .actions button:focus, #outer #main .actions input[type="submit"]:hover, #outer #main .actions input[type="submit"]:focus, #outer #main .actions label:hover { background-color: var(--board); color: var(--ink); box-shadow: none; }
#outer #main .actions span.current, #outer #main .actions a.current, #outer #main .actions a.current:visited { cursor: default; }
#outer #main .actions .heading:not(.landmark) { display: inline-block; margin: 0 6px 0 12px; font-size: 15px; font-weight: 400; }
#outer #main a.rss span { padding: 0; background: none; }
#outer #main .collapsed:not(:where(#chapters .userstuff *)):after, #outer #main .expanded:not(:where(#chapters .userstuff *)):after { content: none; }
#outer #main input[type="submit"], #outer #main p.submit a, #outer #main .submit button, #outer #main p.submit button, #outer #main dd.submit input, #outer #main fieldset button.action, #modal .action, #tos_prompt .submit button, #tos_prompt .submit input { display: inline-block; box-sizing: border-box; width: auto; height: auto; margin: 0; padding: 9px 18px; background-color: var(--ink); background-image: none; border: none; border-radius: 0; box-shadow: none; color: var(--paper); font-size: 19px; line-height: 1.2; text-align: center; white-space: normal; cursor: pointer; }
#outer #main p.submit:not(:where(#chapters .userstuff *)), #outer #main .submit.actions { text-align: right; }
#outer #main .submit.actions input[type="submit"], #outer #main p.submit.actions button, #outer #main .splash .account p.actions a { font-family: "Palatino Linotype", Palatino, "Book Antiqua", "URW Palladio L", serif; font-weight: 400; text-align: center; }
#outer #main .submit.actions input[type="submit"]:hover, #outer #main .submit.actions input[type="submit"]:focus, #outer #main p.submit.actions button:hover, #outer #main .splash .account p.actions a:hover { background-color: var(--red); color: var(--paper); }
#outer #main input:disabled, #outer #main button:disabled, #tos_prompt button:disabled { opacity: 0.45; cursor: default; }
#outer #main ol.pagination, #outer #main div.pagination:not(:where(#chapters .userstuff *)), #outer #main ol.year { float: none; clear: both; margin: 0 0 18px -12px; text-align: left; }
#outer #main ol.pagination a, #outer #main ol.pagination a:link, #outer #main ol.pagination a:visited, #outer #main ol.pagination span { display: inline-block; padding: 5px 10px; font-weight: 400; }
#outer #main ol.pagination span.disabled { opacity: 0.7; }
#outer #dashboard, #outer #dashboard.own { flex: 1 1 196px; float: none; clear: none; box-sizing: border-box; width: auto; max-width: none; margin: 34px 4% 0; border-radius: 0; opacity: 1; }
#outer #dashboard ul { display: flex; flex-wrap: wrap; float: none; margin: 0; padding: 8px 10px; border: none; text-align: left; }
#outer #dashboard ul + .landmark + ul, #outer #dashboard ul + ul { border-top: 0 solid var(--ink); }
#outer #dashboard li { display: block; flex: 1 1 132px; min-width: 0; margin: 0; padding: 0; }
#outer #dashboard a, #outer #dashboard span { display: block; height: auto; margin: 0; padding: 5px 9px; background: none; border: none; border-radius: 0; box-shadow: none; color: var(--ink); font-weight: 400; line-height: 1.35; text-align: left; white-space: normal; }
#outer #dashboard a:hover, #outer #dashboard a:focus { background: var(--paper); color: var(--ink); }
#outer #dashboard span.current { background: var(--ink); }
#outer #dashboard .landmark { height: 0; margin: 0; padding: 0; font-size: 0; line-height: 0; }
#outer #dashboard ul.secondary { position: static; display: block; margin: 0 0 6px; padding: 4px 0; border-radius: 0; box-shadow: none; }
#outer #dashboard ul.secondary.hidden { display: none; }
#outer #main.filtered { display: flex; flex-wrap: wrap; align-items: flex-start; column-gap: 34px; }
#outer #main.filtered > * { flex: 0 0 100%; box-sizing: border-box; min-width: 0; max-width: 100%; }
#outer #main.filtered:after { content: none; }
#outer #main.filtered > .index, #outer #main.filtered > form.inbox { float: none; width: auto; order: 4; margin: 0; }
#outer #main.filtered > form.filters { order: 3; }
#outer #main.filtered > .pagination, #outer #main.filtered > .index ~ * { order: 5; }
#outer #main.filtered > .pagination:first-of-type { order: 2; }
#outer #main.filtered > .index ~ form.filters { order: 3; }
#outer #main.filtered > .landmark { order: 1; }
#outer #main .index:not(:where(#chapters .userstuff *)) { float: none; clear: none; width: auto; margin: 0; padding: 0; }
#outer #main .index:has(> li.blurb) { flex-wrap: wrap; align-items: stretch; margin: 8px 0 0; padding: 0 3px 0 0; background: none; box-shadow: none; }
#outer #main li.blurb:not(:where(#chapters .userstuff *)) { position: relative; z-index: 0; float: none; clear: none; display: flex; flex-direction: column; flex: 1 1 320px; min-width: 0; border: 0 solid var(--ink); overflow: visible; opacity: 1; color: var(--ink); }
#outer #main li.picture.blurb, #outer #main li.mystery.blurb { padding: 24px 20px 22px; }
#outer #main li.blurb.draft { border-style: dashed; border-radius: 0; }
#outer #main li.blurb .header.module { order: 1; position: static; float: none; box-sizing: border-box; width: auto; min-height: 0; }
#outer #main li.blurb .header .heading, #outer #main li.blurb .header ul { margin: 0; }
#outer #main li.blurb h4.heading { display: block; margin: 0; font-weight: 400; line-height: 1.6; }
#outer #main li.blurb h4.heading a, #outer #main li.blurb h4.heading a:link, #outer #main li.blurb h4.heading a:visited { color: var(--ink); }
#outer #main li.blurb h4.heading a:first-of-type { display: block; font-weight: 400; }
#outer #main li.blurb h4.heading a:hover, #outer #main li.blurb h5.heading a:hover { background: none; color: var(--ink); text-decoration: underline; text-decoration-thickness: 2px; text-underline-offset: 4px; }
#outer #main li.blurb h4.heading img { width: 13px; height: 13px; margin: 0 0 0 5px; vertical-align: baseline; }
#outer #main li.blurb h5.heading { display: block; margin: 0; font-weight: 400; line-height: 1.4; }
#outer #main li.blurb h5.heading .landmark { position: absolute; }
#outer #main li.blurb a.tag, #outer #main a.tag:not(:where(#chapters .userstuff *)) { border: none; background: none; color: var(--ink); line-height: inherit; }
#outer #main li.blurb a.tag:hover, #outer #main a.tag:hover:not(:where(#chapters .userstuff *)) { background: none; color: var(--red); text-decoration: underline; }
#outer #main li.blurb .header .datetime { position: static; margin: 2px 0 0; line-height: 1.5; }
#outer #main li.blurb blockquote.userstuff { order: 2; box-sizing: border-box; width: auto; font-family: "Palatino Linotype", Palatino, "Book Antiqua", "URW Palladio L", serif; text-align: left; }
#outer #main li.blurb blockquote.userstuff p { margin: 0 0 8px; }
#outer #main li.blurb blockquote.userstuff p:last-child { margin: 0; }
#outer #main li.blurb ul.series { order: 3; font-size: 14px; }
#outer #main li.blurb ul.series li { display: block; margin: 0; padding: 0; }
#outer #main li.blurb ul.series a { text-decoration: underline; text-underline-offset: 3px; }
#outer #main li.blurb p.type { order: 3; font-size: 14px; }
#outer #main li.blurb dl.stats { order: 4; float: none; clear: none; display: flex; flex-wrap: wrap; text-align: left; white-space: normal; }
#outer #main li.blurb dl.stats dt { flex: 0 0 82px; box-sizing: border-box; width: 82px; margin: 0; color: var(--faded); line-height: 1.2; }
#outer #main li.blurb dl.stats dd { flex: 0 0 82px; box-sizing: border-box; width: 82px; margin: 0 0 0 -82px; font-weight: 400; line-height: 1.2; }
#outer #main li.blurb dl.stats dt.language, #outer #main li.blurb dl.stats dd.language { flex: 0 0 164px; width: 164px; }
#outer #main li.blurb dl.stats dd.language { margin: 0 0 0 -164px; }
#outer #main li.picture.blurb dl.stats dt, #outer #main li.picture.blurb dl.stats dd { flex: 0 0 128px; width: 128px; }
#outer #main li.picture.blurb dl.stats dd { margin: 0 0 0 -128px; }
#outer #main li.blurb ul.tags { order: 5; padding: 0; line-height: 1.55; }
#outer #main li.blurb ul.tags li { display: inline; margin: 0; padding: 0; }
#outer #main li.blurb ul.tags a.tag:hover { color: var(--ink); text-decoration-thickness: 2px; }
#outer #main li.blurb h6.optional { order: 5; margin: 10px 0 0; font-size: 14px; font-weight: 400; }
#outer #main li.blurb > p { order: 5; margin: 10px 0 0; }
#outer #main li.blurb > p.message { order: 1; margin: 0; padding: 14px 16px; border: 0 solid var(--ink); }
#outer #main li.blurb > p.notice { order: 1; margin: 0 0 12px; }
#outer #main li.blurb ul.actions, #outer #main li.blurb > p.actions { order: 6; float: none; clear: none; margin: 10px 0 0 -10px; }
#outer #main li.blurb .actions a, #outer #main li.blurb ul.actions input[type="submit"], #outer #main li.blurb ul.actions button, #outer #main li.blurb ul.actions span.current { padding: 5px 10px; font-size: 14px; text-underline-offset: 3px; }
#outer #main li.blurb .actions a:hover, #outer #main li.blurb .actions a:focus, #outer #main li.blurb ul.actions input[type="submit"]:hover, #outer #main li.blurb ul.actions button:hover { background-color: var(--ink); color: var(--paper); }
#outer #main li.blurb ul.actions span.current { background: none; color: var(--ink); text-decoration: none; }
#outer #main li.blurb ul.actions input[type="submit"], #outer #main li.blurb ul.actions button { font-family: "Palatino Linotype", Palatino, "Book Antiqua", "URW Palladio L", serif; letter-spacing: 0; }
#outer #main li.blurb form { margin: 0; padding: 0; background: none; border: none; box-shadow: none; }
#outer #main li.blurb ul.required-tags { position: static; display: block; width: auto; margin: 0; padding: 0; font-size: 0; }
#outer #main li.blurb ul.required-tags li, #outer #main li.blurb ul.required-tags li a, #outer #main li.blurb ul.required-tags li span { position: static; display: inline; width: auto; height: auto; margin: 0; padding: 0; background: none; }
#outer #main li.blurb ul.required-tags span.text { width: auto; height: auto; font-size: 0; line-height: 0; color: rgba(0, 0, 0, 0); }
#outer #main li.blurb ul.required-tags span.text:before { font-family: "Palatino Linotype", Palatino, "Book Antiqua", "URW Palladio L", serif; font-weight: 400; line-height: 1.5; letter-spacing: 0; }
#outer #main .required-tags .rating-general-audience > .text:before { content: "General, "; }
#outer #main .required-tags .rating-teen > .text:before { content: "Teen, "; }
#outer #main .required-tags .rating-mature > .text:before { content: "Mature, "; }
#outer #main .required-tags .rating-explicit > .text:before { content: "Explicit, "; }
#outer #main .required-tags .rating-notrated > .text:before { content: "Not rated, "; }
#outer #main .required-tags .warning-no > .text:before { content: "no warnings, "; }
#outer #main .required-tags .warning-yes > .text:before { content: "has warnings, "; }
#outer #main .required-tags .warning-choosenotto > .text:before { content: "chose not to warn, "; }
#outer #main .required-tags .category-gen > .text:before { content: "gen, "; }
#outer #main .required-tags .category-het > .text:before { content: "F/M, "; }
#outer #main .required-tags .category-slash > .text:before { content: "M/M, "; }
#outer #main .required-tags .category-femslash > .text:before { content: "F/F, "; }
#outer #main .required-tags .category-multi > .text:before { content: "multi, "; }
#outer #main .required-tags .category-other > .text:before { content: "other, "; }
#outer #main .required-tags .category-none > .text:before { content: "no category, "; }
#outer #main .required-tags .complete-yes > .text:before { content: "complete"; }
#outer #main .required-tags .complete-no > .text:before { content: "in progress"; }
#outer #main .required-tags .external-work > .text:before { content: "posted elsewhere"; }
#outer #main .required-tags .rating:before, #outer #main .required-tags .warnings:before, #outer #main .required-tags .category:before { position: absolute; bottom: 14px; box-sizing: border-box; width: 44px; height: 44px; border: 0 solid var(--ink); color: var(--ink); font-size: 28px; line-height: 38px; letter-spacing: 0; text-align: center; background-repeat: no-repeat; }
#outer #main .required-tags .rating:before { left: 18px; }
#outer #main .required-tags .warnings:before { left: 71px; }
#outer #main .required-tags .category:before { left: 124px; font-size: 17px; }
#outer #main .required-tags .rating-general-audience:before { content: "G"; }
#outer #main .required-tags .rating-teen:before { content: "T"; }
#outer #main .required-tags .rating-mature:before { content: "M"; }
#outer #main .required-tags .rating-explicit:before { content: "E"; background-color: var(--ink); color: var(--board); }
#outer #main .required-tags .rating-notrated:before { content: "\2013"; }
#outer #main .required-tags .category-gen:before { content: "GEN"; }
#outer #main .required-tags .category-het:before { content: "F/M"; }
#outer #main .required-tags .category-slash:before { content: "M/M"; }
#outer #main .required-tags .category-femslash:before { content: "F/F"; }
#outer #main .required-tags .category-multi:before { content: "MIX"; }
#outer #main .required-tags .category-other:before { content: "ETC"; }
#outer #main .required-tags .category-none:before { content: "\2013"; }
#outer #main .required-tags .warnings:before { background-image: linear-gradient(var(--ink), var(--ink)), linear-gradient(var(--ink), var(--ink)), radial-gradient(ellipse 9px 15px at 50% 0, var(--ink) 97%, rgba(51, 41, 28, 0) 100%); background-size: 16px 3px, 3px 11px, 24px 18px; background-position: 11px 31px, 17.5px 21px, 7px 5px; }
#outer #main .required-tags .warning-choosenotto:before { content: "?"; background-image: none; }
#outer #main .required-tags .warning-yes:before { background-color: var(--red); border-color: var(--red); background-image: conic-gradient(from 200deg at 60% 0, var(--red) 0deg 38deg, rgba(179, 38, 30, 0) 38.6deg), linear-gradient(var(--paper), var(--paper)), linear-gradient(var(--paper), var(--paper)), radial-gradient(ellipse 9px 15px at 50% 0, var(--paper) 97%, rgba(255, 255, 255, 0) 100%); background-size: 24px 13px, 16px 3px, 3px 11px, 24px 18px; background-position: 7px 5px, 11px 31px, 17.5px 21px, 7px 5px; }
#outer #main .required-tags .complete-yes:before { position: absolute; left: 50%; top: -6px; width: 78px; height: 36px; margin: 0 0 0 -39px; background-color: var(--tape); opacity: 0.94; background-image: linear-gradient(rgba(255, 255, 255, 0.55), rgba(255, 255, 255, 0.55)), url(https://i.postimg.cc/D03FXtH7/grain.png), conic-gradient(from 135deg at 50% 0, var(--board) 0deg 90deg, rgba(205, 166, 108, 0) 90.6deg); background-size: 400px 400px, 400px 400px, 9.75px 5px; background-position: 0 0, 0 0, 0 100%; background-repeat: repeat, repeat, repeat-x; }
#outer #main .required-tags .complete-no:before, #outer #main .required-tags .complete-no:after { position: absolute; bottom: 100%; box-sizing: border-box; width: 47%; height: 20px; border: solid var(--ink); border-width: 0; background-color: var(--board-light); background-image: none; background-size: 512px 512px; transition: transform 0.2s ease; }
#outer #main .required-tags .complete-no:before { left: -3px; transform: skewX(-32deg); transform-origin: 0 100%; }
#outer #main .required-tags .complete-no:after { right: -3px; transform: skewX(32deg); transform-origin: 100% 100%; }
#outer #main li.blurb:hover .complete-no:before { transform: skewX(12deg); }
#outer #main li.blurb:hover .complete-no:after { transform: skewX(-12deg); }
#outer #main li.picture.blurb .header.module { min-height: 106px; padding-right: 108px; }
#outer #main li.skins.blurb .header.module, #outer #main li.mystery.blurb .header.module { min-height: 0; padding-right: 16px; }
#outer #main li.picture.blurb div.icon:empty, #outer #main li.mystery.blurb div.icon:empty { display: none; }
#outer #main li.skins.blurb p.status { position: static; display: block; margin: 0; font-size: 14px; }
#outer #main li.picture.blurb div.icon { position: absolute; left: auto; box-sizing: border-box; margin: 0; }
#outer #main li.picture.blurb div.icon a, #outer #main li.picture.blurb div.icon img { position: static; display: block; width: 60px; height: 68px; margin: 0; padding: 0; background: none; border: none; }
#outer #main li.mystery.blurb { padding-bottom: 150px; }
#outer #main li.mystery.blurb h4.heading { font-family: "Palatino Linotype", Palatino, "Book Antiqua", "URW Palladio L", serif; font-size: 23px; font-weight: 400; line-height: 1.16; }
#outer #main li.mystery.blurb blockquote.userstuff { flex: 0 0 auto; }
#outer #main li.mystery.blurb:after { color: var(--ink); font-size: 116px; line-height: 1; text-align: center; }
#outer #main li.blurb p.status { position: absolute; z-index: 2; display: flex; width: auto; margin: 0; }
#outer #main li.blurb p.status span, #outer #main li.blurb p.status a { position: static; display: block; width: auto; height: auto; margin: 0; padding: 0; background: none; border: none; font-size: 0; line-height: 0; }
#outer #main li.blurb p.status > a > span:before { display: block; margin: 0 6px 0 0; font-weight: 400; line-height: 1.4; }
#outer #main li.blurb p.status .rec:before { content: "Rec"; background: var(--red); }
#outer #main li.blurb p.status .private:before { content: "Private"; }
#outer #main li.blurb p.status a > .hidden:before { content: "Hidden"; }
#outer #main li.blurb p.status .count a { padding: 3px 9px; background: var(--paper); font-family: "Palatino Linotype", Palatino, "Book Antiqua", "URW Palladio L", serif; font-size: 13px; font-weight: 400; line-height: 1.4; }
#outer #main li.blurb .user.module, #outer #main li.blurb .recent.module { order: 7; position: relative; float: none; clear: none; box-sizing: border-box; width: auto; margin: 16px 0 6px; overflow: visible; opacity: 1; }
#outer #main li.blurb .recent.module { padding: 0; background: none; border: none; }
#outer #main li.blurb .user h5.byline, #outer #main li.blurb li.short h5.byline { margin: 0; font-size: 14px; font-weight: 400; }
#outer #main li.blurb .user h5.byline a { text-decoration: underline; text-underline-offset: 3px; }
#outer #main li.blurb .user p.datetime, #outer #main li.blurb li.short p.datetime { position: static; margin: 0; font-size: 13px; }
#outer #main li.blurb .user h6.meta, #outer #main li.blurb li.short h6.meta { display: inline; margin: 0 4px 0 0; font-family: "Palatino Linotype", Palatino, "Book Antiqua", "URW Palladio L", serif; font-size: 13px; font-weight: 400; line-height: 1.6; }
#outer #main li.blurb .user ul.meta, #outer #main li.blurb li.short ul.meta { display: inline; margin: 0; padding: 0; font-family: "Palatino Linotype", Palatino, "Book Antiqua", "URW Palladio L", serif; font-size: 13px; line-height: 1.6; }
#outer #main li.blurb .user blockquote.userstuff, #outer #main li.blurb li.short blockquote.userstuff { margin: 8px 0 0; padding: 0 0 0 12px; background: none; border: none; border-left: 0 solid var(--ink); font-family: Georgia, "Times New Roman", serif; font-size: 15px; }
#outer #main li.blurb .user ul.actions, #outer #main li.blurb li.short ul.actions { margin: 6px 0 0 -10px; }
#outer #main li.blurb li.short.blurb { display: block; flex: 1 1 100%; }
#outer #main li.blurb li.short .header.module { position: relative; min-height: 0; padding: 0; background: none; border: none; }
#outer #main li.blurb li.short p.status { top: 0; right: 0; }
#outer #main li.blurb .recent.module ~ ul.actions { order: 8; margin-top: 0; }
#outer #main li.blurb .new.dynamic { order: 8; position: static; background: none; }
#outer #main li.blurb h4.viewed { margin: 0; padding: 0; background: none; font-family: "Palatino Linotype", Palatino, "Book Antiqua", "URW Palladio L", serif; font-size: 14px; font-weight: 400; line-height: 1.45; }
#outer #main li.blurb h4.viewed span { font-family: "Palatino Linotype", Palatino, "Book Antiqua", "URW Palladio L", serif; }
#outer #main .prompt.index li.blurb h4.heading { font-size: 18px; font-weight: 400; line-height: 1.35; }
#outer #main .prompt.index li.blurb h4.heading a:first-of-type { display: inline; font-size: 18px; letter-spacing: 0; text-decoration: underline; }
#outer #main li.blurb .listbox { order: 7; margin: 14px 0 0; }
#outer #main form.filters { position: static; float: none; clear: none; box-sizing: border-box; width: auto; min-width: 0; max-width: 100%; margin: 26px 0 30px; border: 0 solid var(--ink); border-top: none; right: auto; }
#outer #main form.filters fieldset, #outer #main form.filters dl, #outer #main form.filters dl dl { position: static; display: block; float: none; width: auto; margin: 0; padding: 0; background: none; border: none; box-shadow: none; overflow: visible; }
#outer #main form.filters legend { display: none; }
#outer #main form.filters dt, #outer #main form.filters dd { display: block; float: none; clear: none; box-sizing: border-box; width: auto; min-width: 0; margin: 0; padding: 0; border: none; }
#outer #main form.filters dd.hidden { display: none; }
#outer #main form.filters dd.submit input[type="submit"] { display: block; width: 100%; min-height: 0; text-align: center; }
#outer #main form.filters dd.submit input[type="submit"]:hover, #outer #main form.filters dd.submit input[type="submit"]:focus { background-color: var(--red); color: var(--paper); }
#outer #main form.filters dt.heading { margin: 18px 0 2px; padding: 12px 0 0; border-top: 0 solid var(--ink); }
#outer #main form.filters h4.heading { display: inline; margin: 0; line-height: 1.2; }
#outer #main form.filters dt > label { display: block; margin: 0; padding: 0; }
#outer #main form.filters dt.sort, #outer #main form.filters dt.search, #outer #main form.filters dt.autocomplete, #outer #main form.filters .range dt { margin: 12px 0 3px; }
#outer #main form.filters dt.bookmarker { margin: 10px 0 0; padding: 10px 0 0; border-top: 0 solid var(--ink); }
#outer #main form.filters .expander { display: block; box-sizing: border-box; width: 100%; height: auto; min-height: 0; margin: 0; background: none; border: none; border-radius: 0; box-shadow: none; color: var(--ink); font-family: "Palatino Linotype", Palatino, "Book Antiqua", "URW Palladio L", serif; font-weight: 400; line-height: 1.4; text-align: left; white-space: normal; cursor: pointer; }
#outer #main form.filters .expander:hover { text-decoration: underline; text-decoration-thickness: 2px; text-underline-offset: 3px; }
#outer #main form.filters .expander:after { content: "+"; float: right; font-size: 20px; line-height: 1; }
#outer #main form.filters .expanded .expander:after { content: "\2013"; }
#outer #main form.filters ul { margin: 0; padding: 0; }
#outer #main form.filters li { display: block; margin: 0; line-height: 1.4; }
#outer #main form.filters li label { display: flex; align-items: baseline; margin: 0; cursor: pointer; }
#outer #main form.filters .indicator { flex: 0 0 auto; }
#outer #main form.filters .indicator:before { content: ""; display: inline-block; box-sizing: content-box; padding: 0; background: var(--paper); }
#outer #main form.filters input:checked + .indicator:before { background: var(--ink); }
#outer #main form.filters .exclude input:checked + .indicator:before { background: var(--red); }
#outer #main form.filters input:focus + .indicator + span { outline: 3px solid var(--red); outline-offset: 2px; }
#outer #main form.filters input[type="text"], #outer #main form.filters select { width: 100%; }
#outer #main form.filters dd.more { margin: 0 0 18px; }
#outer #main form.filters p.footnote { float: none; margin: 12px 0 0; padding: 0; font-size: 13px; text-align: center; }
#outer #main form.filters p.footnote a { text-decoration: underline; }
#outer.filtering { right: 0; }
#outer.filtering #main form.filters #leave_filters { position: static; display: block; box-sizing: border-box; margin: 14px 0 0; padding: 9px 12px; background: none; border: 0 solid var(--ink); font-size: 0; text-align: center; }
#outer.filtering #main form.filters #leave_filters:before { content: "Close filters"; color: var(--ink); font-size: 15px; font-weight: 400; line-height: 1.4; }
#outer #main form.filters p.narrow-shown { margin: 0; padding: 0; }
#outer #main #inbox-filters dt { margin: 14px 0 4px; font-size: 15px; font-weight: 400; }
#outer #main ul.work.navigation { position: relative; display: flex; flex-wrap: wrap; justify-content: center; margin: 0 0 22px; }
#outer #main ul.work.navigation > li:not(.hidden) { position: static; margin: 0; }
#outer #main .secondary:not(:where(#chapters .userstuff *)), #outer #main .work.navigation .secondary, #outer #main .work.navigation .download .secondary { position: absolute; z-index: 56; left: 0; right: 0; top: 100%; box-sizing: border-box; width: max-content; min-width: 200px; max-width: 100%; margin: 4px auto 0; padding: 7px 0; box-shadow: none; overflow: visible; text-align: left; }
#outer #main .secondary.hidden { display: none; }
#outer #main .work.navigation .expanded + .secondary { display: block; }
#outer #main .secondary li { display: block; margin: 0; padding: 0; }
#outer #main .secondary li a, #outer #main .actions .secondary a:link { display: block; padding: 8px 15px; font-size: 15px; }
#outer #main #chapter_index p { display: flex; align-items: center; margin: 0; padding: 6px 12px; }
#outer #main #chapter_index select { flex: 1 1 150px; width: 100%; min-width: 0; max-width: 260px; margin: 0 8px 0 0; }
#outer #main .work.navigation .download { padding: 0; background: none; border: none; box-shadow: none; }
#outer #main .wrapper:has(> .meta) { box-shadow: none; }
#outer #main dl.meta { float: none; clear: none; display: grid; grid-template-columns: auto 1fr; box-sizing: border-box; max-width: 800px; margin: 0 auto 60px; padding: 0; border: 0 solid var(--ink); overflow: visible; }
#outer #main .home dl.meta, #outer #main dl.series.meta { max-width: 720px; margin: 0 0 40px; }
#outer #main dl.meta > dt, #outer #main dl.meta > dd { float: none; clear: none; width: auto; min-width: 0; margin: 0; }
#outer #main dl.meta > dt { grid-column: 1; padding: 7px 14px; border: solid var(--ink); border-width: 0; font-weight: 400; line-height: 1.55; }
#outer #main dl.meta > dd { grid-column: 2; padding: 6px 14px; border-bottom: 0 solid var(--ink); font-weight: 400; line-height: 1.5; }
#outer #main dl.meta > dt:last-of-type, #outer #main dl.meta > dd:last-of-type { border-bottom: none; }
#outer #main dl.meta dd ul { margin: 0; padding: 0; }
#outer #main dl.meta dd li { display: inline; margin: 0; padding: 0; }
#outer #main dl.meta dd a { color: var(--ink); }
#outer #main dl.meta dd a:hover { color: var(--red); text-decoration: underline; }
#outer #main dl.meta dd p { margin: 0 0 8px; }
#outer #main dl.meta dd blockquote.userstuff { margin: 0; padding: 0; border: none; font-size: 16px; font-weight: 400; }
#outer #main dl.meta dl.stats { float: none; clear: none; margin: 0; padding: 0; text-align: left; white-space: nowrap; background: none; }
#outer #main dl.stats dt, #outer #main dl.stats dd { display: inline; float: none; clear: none; width: auto; min-width: 0; margin: 0; padding: 0; }
#outer #main dl.stats dd { white-space: normal; }
#outer #main dl.stats dd:after { content: " "; }
#outer #main dl.meta dl.stats dt { font-family: "Palatino Linotype", Palatino, "Book Antiqua", "URW Palladio L", serif; font-size: 13px; font-weight: 400; }
#outer #main dl.meta dl.stats dd { margin: 0 12px 0 2px; font-size: 15px; font-weight: 400; }
#outer #work-skin.wrapper { position: relative; display: flex; justify-content: center; box-sizing: border-box; width: fit-content; max-width: 100%; margin: 0 auto; overflow: visible; }
#outer #workskin { position: relative; flex: 0 1 auto; box-sizing: content-box; width: 624px; min-width: 0; max-width: none; margin: 0; border: none; overflow: visible; color: var(--ink); font-size: 18px; line-height: 1.6; }
#outer #workskin .preface:not(:where(#chapters .userstuff *)) { float: none; margin: 0; padding: 0; border: none; }
#outer #workskin > .preface:first-of-type h2.title { position: relative; }
#outer #workskin > .preface:first-of-type h3.byline { position: relative; }
#outer #workskin h2.title { display: block; border: none; color: var(--ink); line-height: 1.08; text-align: left; word-break: normal; overflow-wrap: break-word; }
#outer #workskin h2.title img { width: 20px; height: 20px; }
#outer #workskin h3.byline { color: var(--ink); font-size: 19px; font-weight: 400; line-height: 1.4; text-align: left; }
#outer #workskin h3.byline:before { content: "by "; font-weight: 400; }
#outer #workskin h3.byline a:hover { color: var(--ink); text-decoration: underline; text-decoration-thickness: 2px; text-underline-offset: 4px; }
#outer #workskin > .preface:first-of-type h2.title:before { position: absolute; left: 50%; top: -18px; width: 96px; height: 56px; margin: 0 0 0 -48px; background-color: var(--tape); opacity: 0.94; background-image: linear-gradient(rgba(255, 255, 255, 0.55), rgba(255, 255, 255, 0.55)), url(https://i.postimg.cc/D03FXtH7/grain.png), conic-gradient(from 135deg at 50% 0, var(--board) 0deg 90deg, rgba(205, 166, 108, 0) 90.6deg); background-size: 400px 400px, 400px 400px, 9.6px 5px; background-position: 0 0, 0 0, 0 100%; background-repeat: repeat, repeat, repeat-x; }
#outer #workskin .preface .module { float: none; min-height: 0; width: auto; margin: 24px 0 0; padding: 0; }
#outer #workskin .preface .module h3.heading, #outer #workskin .preface .jump { margin: 0 0 3px; border: none; font-family: "Palatino Linotype", Palatino, "Book Antiqua", "URW Palladio L", serif; font-size: 14px; font-weight: 400; letter-spacing: 0; line-height: 1.4; }
#outer #workskin .preface blockquote { margin: 0; padding: 0; border: none; font-size: 16.5px; line-height: 1.55; }
#outer #workskin .preface blockquote p { margin: 0 0 0.7em; }
#outer #workskin .preface .module ul { margin: 0 0 8px; padding: 0; font-size: 16px; }
#outer #workskin .preface .module li { display: block; margin: 0 0 4px; padding: 0; }
#outer #workskin .preface a { text-decoration: underline; text-underline-offset: 3px; }
#outer #workskin h3.title a, #outer #workskin h3.byline a { text-decoration: none; }
#outer #workskin .afterword:not(:where(#chapters .userstuff *)) { margin: 44px 0 0; padding: 4px 0 0; border-top: 0 solid var(--ink); }
#outer #chapters { margin: 34px 0 0; padding: 0; }
#outer #workskin .chapter.preface, #outer #workskin .chapter > .preface { border: none; }
#outer #workskin .chapter + .chapter { margin: 60px 0 0; }
#outer #workskin .chapter h3.title { margin: 0 0 18px; color: var(--ink); line-height: 1.2; text-align: left; word-break: normal; }
#outer #workskin .chapter h3.title a:hover { color: var(--ink); text-decoration: underline; text-decoration-thickness: 3px; text-underline-offset: 5px; }
#outer #chapters .userstuff { line-height: 1.7; }
#outer #chapters .userstuff.module { float: none; margin: 26px 0 0; padding: 0 0 20px; }
#outer .userstuff h1:not(:where(#chapters .userstuff *)), #outer .userstuff h2:not(:where(#chapters .userstuff *)), #outer .userstuff h3:not(:where(#chapters .userstuff *)), #outer .userstuff h4:not(:where(#chapters .userstuff *)), #outer .userstuff h5:not(:where(#chapters .userstuff *)), #outer .userstuff h6:not(:where(#chapters .userstuff *)) { color: var(--ink); border: none; }
#outer .userstuff blockquote:not(:where(#chapters .userstuff *)) { margin: 1em 0 1em 1em; padding: 2px 0 2px 1em; border: none; font-family: inherit; font-size: 1em; }
#outer .userstuff a:not(:where(#chapters .userstuff *)) { color: var(--ink); text-decoration: underline; text-underline-offset: 3px; }
#outer .userstuff a:hover:not(:where(#chapters .userstuff *)) { color: var(--red); }
#outer .userstuff img:not(:where(#chapters .userstuff *)) { max-width: 100%; height: auto; }
#outer .userstuff table:not(:where(#chapters .userstuff *)), #outer .userstuff th:not(:where(#chapters .userstuff *)), #outer .userstuff td:not(:where(#chapters .userstuff *)) { background: none; border: 0 solid var(--ink); }
#outer .userstuff th:not(:where(#chapters .userstuff *)), #outer .userstuff td:not(:where(#chapters .userstuff *)) { padding: 6px 10px; }
#outer .userstuff pre:not(:where(#chapters .userstuff *)), #outer .userstuff code:not(:where(#chapters .userstuff *)), #outer .userstuff kbd:not(:where(#chapters .userstuff *)) { font-family: "Palatino Linotype", Palatino, "Book Antiqua", "URW Palladio L", serif; font-size: 0.92em; }
#outer #main .userstuff hr:not(:where(#chapters .userstuff *)) { border: none; }
.userstuff p { margin: 0 0 1.05em; }
.userstuff a, .userstuff a:link, .userstuff a:visited { border: none; color: var(--ink); text-underline-offset: 3px; }
.userstuff h1, .userstuff h2, .userstuff h3, .userstuff h4, .userstuff h5, .userstuff h6 { border: none; color: var(--ink); }
.userstuff blockquote { margin: 1em 0 1em 1em; padding: 2px 0 2px 1em; border: none; font-family: inherit; font-size: 1em; }
.userstuff img { max-width: 100%; height: auto; }
.userstuff table, .userstuff th, .userstuff td { background: none; border: 0 solid var(--ink); }
.userstuff th, .userstuff td { padding: 6px 10px; }
.userstuff pre, .userstuff code, .userstuff kbd { font-family: "Palatino Linotype", Palatino, "Book Antiqua", "URW Palladio L", serif; font-size: 0.92em; }
#outer #feedback { max-width: 850px; margin: 34px auto 0; }
#outer #main #feedback > ul.actions { display: flex; flex-wrap: wrap; align-items: center; justify-content: center; margin: 0; }
#outer #main #kudo_submit { border-radius: 8px; line-height: 1.2; letter-spacing: 0.03em; transition: transform 0.12s ease; }
#outer #main #kudos { margin: 0; }
#outer #main p.kudos:not(:where(#chapters .userstuff *)) { min-height: 0; margin: 30px 0 40px; padding: 0 0 8px; background: none; border-bottom: 0 solid var(--ink); font-family: "Palatino Linotype", Palatino, "Book Antiqua", "URW Palladio L", serif; line-height: 1.5; }
#outer #main p.kudos:not(:where(#chapters .userstuff *)):before { display: block; margin: 0 0 2px; font-family: "Palatino Linotype", Palatino, "Book Antiqua", "URW Palladio L", serif; font-weight: 400; }
#outer #main p.kudos a:hover { color: var(--red); }
#outer #main #feedback .post, #outer #main #feedback fieldset { background: none; border: none; box-shadow: none; margin: 0; padding: 0; overflow: visible; }
#outer #main #feedback form { margin: 0; padding: 0; background: none; border: none; box-shadow: none; }
#outer #main #feedback form p, #outer #main #feedback form dl { margin: 0; padding: 0; background: none; border: none; box-shadow: none; }
#outer #main #feedback h4.heading { margin: 0 0 2px; font-size: 22px; line-height: 1.3; }
#outer #main #feedback .footnote { float: none; margin: 0; color: var(--faded); font-size: 13px; text-align: left; }
#outer #main #feedback textarea { min-height: 130px; margin: 8px 0; }
#outer #main #feedback p.submit { display: flex; flex-wrap: wrap; justify-content: flex-end; align-items: center; }
#outer #main .character_counter:not(:where(#chapters .userstuff *)) { float: none; margin: 0; padding: 0; color: var(--faded); font-size: 13px; text-align: right; }
#outer #main ol.thread { margin: 0; padding: 0; }
#outer #main ol.thread > li { display: block; margin: 0; padding: 0; background: none; }
#outer #main .thread .thread { margin-left: 5%; }
#outer #main li.comment:not(:where(#chapters .userstuff *)), #outer #main .thread li.comment, #outer #main div.comment:not(:where(#chapters .userstuff *)) { position: relative; box-sizing: border-box; min-height: 142px; border: 0 solid var(--ink); opacity: 1; overflow: visible; }
#outer #main li.comment:not(:where(#chapters .userstuff *)):before, #outer #main div.comment:not(:where(#chapters .userstuff *)):before { content: ""; float: right; width: 104px; height: 98px; }
#outer #main li.comment:not(:has(> .icon)), #outer #main div.comment:not(:has(> .icon)) { min-height: 0; }
#outer #main li.comment:not(:has(> .icon)):before, #outer #main div.comment:not(:has(> .icon)):before { content: none; }
#outer #main div.post.comment { min-height: 0; margin: 0; padding: 0; background: none; border: none; }
#outer #main li.comment h4.byline { margin: 0 0 6px; padding: 0; background: none; line-height: 1.4; }
#outer #main li.comment h4.byline a:hover { text-decoration: underline; }
#outer #main li.comment h4.byline:after { content: none; }
#outer #main li.comment h4.byline .parent, #outer #main li.comment h4.byline .posted, #outer #main li.comment h4.byline .status { color: var(--faded); font-family: "Palatino Linotype", Palatino, "Book Antiqua", "URW Palladio L", serif; font-size: 13px; font-weight: 400; }
#outer #main li.comment h4.byline .posted { display: block; float: none; }
#outer #main li.comment h4.byline .role { font-weight: 400; }
#outer #main li.comment div.icon { position: absolute; float: none; box-sizing: content-box; margin: 0; border: none; }
#outer #main li.comment div.icon a, #outer #main li.comment div.icon span, #outer #main li.comment div.icon img { display: block; width: 66px; height: 72px; margin: 0; border: none; }
#outer #main li.comment .userstuff { clear: none; min-height: 0; margin: 0; padding: 0; background: none; border: none; line-height: 1.55; }
#outer #main li.comment .userstuff p { margin: 0 0 0.7em; }
#outer #main li.comment p.message { margin: 0; padding: 0 0 8px; }
#outer #main li.comment p.edited { margin: 6px 0 0; color: var(--faded); font-size: 13px; }
#outer #main li.comment ul.actions { clear: none; margin: 6px 0 0 -12px; }
#outer #main li.comment ul.actions a, #outer #main li.comment ul.actions label, #outer #main li.comment ul.actions button, #outer #main li.comment ul.actions input[type="submit"] { padding: 6px 12px; font-size: 14px; }
#outer #main li.comment ul.actions label input { margin: 0 4px 0 0; }
#outer #main li.comment div[id*="reply_placeholder"], #outer #main li.comment .dynamic { position: static; clear: both; margin: 14px 0 0; padding: 14px 0 0; background: none; border-top: 0 solid var(--ink); }
#outer #main li.comment p.email, #outer #main li.comment p.ip { margin: 4px 0; font-size: 13px; text-align: left; }
#outer #main form.inbox { width: auto; overflow: visible; }
#outer #main form.inbox fieldset, #outer #main form.inbox fieldset.actions { margin: 0; padding: 0; background: none; border: none; box-shadow: none; overflow: visible; }
#outer #main form.inbox fieldset.actions ul { margin: 0 0 0 -12px; }
#outer #main form.inbox fieldset.comments { margin: 0 0 14px; }
#outer #main #feedback ol.pagination { margin-top: 22px; }
#outer #main span.unread:not(:where(#chapters .userstuff *)), #outer #main span.replied:not(:where(#chapters .userstuff *)) { display: inline-block; height: auto; margin: 0 6px 0 12px; padding: 2px 9px; border-radius: 0; font-family: "Palatino Linotype", Palatino, "Book Antiqua", "URW Palladio L", serif; font-weight: 400; line-height: 1.4; }
#outer #main .listbox:not(:where(#chapters .userstuff *)), #outer #main fieldset.listbox:not(:where(#chapters .userstuff *)) { float: none; clear: none; box-sizing: border-box; width: auto; margin: 0 0 28px; padding: 0; border: 0 solid var(--ink); box-shadow: none; overflow: visible; }
#outer #main .listbox > .heading, #outer #main .listbox > h3.heading, #outer #main .listbox > h4.heading, #outer #main .listbox > h5.heading { display: block; margin: 0; border-bottom: 0 solid var(--ink); color: var(--ink); line-height: 1.2; }
#outer #main .listbox > .heading.landmark { padding: 0; border: none; font-size: 0; line-height: 0; }
#outer #main .listbox > .heading a, #outer #main .listbox > .heading a:visited { padding: 0; color: var(--ink); }
#outer #main .listbox > .heading a:hover { color: var(--ink); }
#outer #main .listbox .index { float: none; width: auto; margin: 0; background: none; box-shadow: none; }
#outer #main .listbox .index > li:not(.blurb):not(.listbox) { margin: 0; padding: 4px 0; line-height: 1.45; }
#outer #main .listbox .index.commas > li, #outer #main .listbox ul.commas > li { display: inline; padding: 0; }
#outer #main .listbox .index > li:not(.blurb) > a { font-weight: 400; }
#outer #main .listbox .index > li:not(.blurb) > a:hover { text-decoration: underline; text-underline-offset: 3px; }
#outer #main .listbox > .actions, #outer #main .listbox > p.actions { margin: 0; padding: 0 4px 10px; }
#outer #main .listbox > .notice { margin: 12px 16px; }
#outer #main .listbox .listbox { margin: 12px 16px; border-width: 0; }
#outer #main .listbox:has(> .index > li.blurb) { padding: 0; background: none; border: none; }
#outer #main .listbox:has(> .index > li.blurb) > .heading { padding: 0 0 4px; background: none; border: none; font-size: 30px; }
#outer #main .listbox:has(> .index > li.blurb) > .index { padding: 0 3px 0 0; }
#outer #main .listbox:has(> .index > li.blurb) > .actions { margin: 0 0 0 -12px; padding: 0; }
#outer #main ul.media:not(:where(#chapters .userstuff *)), #outer #main ol.alphabet.index, #outer #main ul.statistics.index { display: flex; flex-wrap: wrap; align-items: stretch; margin: 14px 0 0; padding: 0 3px 0 0; }
#outer #main ul.media > .listbox, #outer #main ol.alphabet.index > .listbox, #outer #main ul.statistics.index > .listbox { float: none; clear: none; display: block; flex: 1 1 330px; min-width: 0; min-height: 0; width: auto; margin: 0 -3px -3px 0; }
#outer #main ol.alphabet .listbox li, #outer #main ol.alphabet .listbox .tags li { display: block; float: none; width: auto; margin: 0; }
#outer #main ol.alphabet .listbox > .heading .action { float: right; height: auto; margin: 0; padding: 0 6px; background: none; border: none; box-shadow: none; font-size: 20px; line-height: 1.2; }
#outer #main ul.alphabet.actions { display: flex; flex-wrap: wrap; margin: 14px 0 6px; }
#outer #main ul.alphabet.actions li a:not(.hidden) { min-width: 38px; margin: 0 -2px -2px 0; padding: 6px 8px; border: 0 solid var(--ink); font-size: 19px; line-height: 1.2; text-align: center; }
#outer #main #media-filter fieldset { max-width: 460px; }
#outer #main #media-filter p { display: flex; margin: 0; padding: 0; }
#outer #main #media-filter select { flex: 1 1 auto; margin: 0 10px 0 0; }
#outer #main ul.tags.cloud { margin: 20px 0; padding: 22px; border: 0 solid var(--ink); line-height: 1.9; text-align: center; }
#outer #main ul.tags.cloud li { display: inline-block; margin: 0 9px; padding: 0; }
#outer #main ul.cloud a { font-size: 14px; font-weight: 400; }
#outer #main ul.cloud a.cloud3 { font-size: 16px; }
#outer #main ul.cloud a.cloud4 { font-size: 18px; font-weight: 400; }
#outer #main ul.cloud a.cloud5 { font-size: 21px; font-weight: 400; }
#outer #main ul.cloud a.cloud6 { font-size: 25px; font-weight: 400; }
#outer #main ul.cloud a.cloud7 { font-size: 30px; font-weight: 400; }
#outer #main ul.cloud a.cloud8 { font-size: 36px; font-weight: 400; }
#outer #main .tag.index > li, #outer #main .fandoms.index > li { padding: 5px 0; }
#outer #main ul.tree:not(:where(#chapters .userstuff *)) { margin: 0; padding: 8px 16px; }
#outer #main ul.tree ul.tree { padding: 0 0 0 20px; }
#outer #main ul.tree li { margin: 0; padding: 3px 0; }
#outer #main ol.chapter.index, #outer #main ul.chapter.index { border: 0 solid var(--ink); }
#outer #main ol.chapter.index li { margin: 0; font-weight: 400; }
#outer #main ol.chapter.index li:last-child { border-bottom: none; }
#outer #main ol.chapter.index a:hover { text-decoration: underline; }
#outer #main ol.chapter.index .datetime { font-weight: 400; }
#outer #main .home:not(:where(#chapters .userstuff *)) { margin: 0; padding: 0; }
#outer #main .primary.header { position: relative; float: none; box-sizing: border-box; width: auto; min-height: 112px; margin: 0 0 24px; padding: 0 122px 0 0; }
#outer #main .primary.header:has(> .icon:empty) { min-height: 0; padding: 0; }
#outer #main .primary.header h2.heading { margin: 0 0 6px; border: none; text-align: left; }
#outer #main .primary.header > .icon { position: absolute; right: 0; left: auto; top: 0; box-sizing: border-box; margin: 0; }
#outer #main .primary.header > .icon:empty { display: none; }
#outer #main .primary.header .icon a, #outer #main .primary.header .icon img { position: static; display: block; width: 82px; height: 90px; margin: 0; padding: 0; background: none; border: none; }
#outer #main .primary.header ul.navigation, #outer #main .primary.header .navigation.module { margin: 0 0 6px -12px; }
#outer #main .primary.header .userstuff, #outer #main .primary.header dl.stats, #outer #main .primary.header .type { clear: none; margin: 8px 0 0; }
#outer #main .module:not(:where(#chapters .userstuff *)) { float: none; clear: none; width: auto; }
#outer #main dl.statistics { display: flex; flex-wrap: wrap; }
#outer #main .home dl.statistics, #outer #main dl.statistics { max-width: none; margin: 0 0 24px; }
#outer #main dl.statistics > dt, #outer #main dl.statistics > dd { flex: 0 0 168px; box-sizing: border-box; width: 168px; border: none; }
#outer #main dl.statistics > dt { height: 74px; padding: 12px 0 0 16px; font-size: 13px; }
#outer #main dl.statistics > dd { margin-left: -168px; padding: 31px 0 0 16px; line-height: 1.2; }
#outer #main #stat_chart, #outer #main .statistics.chart { box-sizing: border-box; max-width: 100%; margin: 0 0 24px; border: 0 solid var(--ink); overflow: auto; }
#outer #main .statistics .index > li, #outer #main .statistics .index li:nth-of-type(even) { background: none; }
#outer #main .statistics .index > li:not(.listbox) { padding: 9px 0; border-bottom: 0 solid var(--ink); }
#outer #main .statistics .index > li:not(.listbox):last-child { border-bottom: none; }
#outer #main .statistics .index dl { margin: 0; }
#outer #main .statistics .index dt, #outer #main .statistics .index dd { margin: 0; }
#outer #main .statistics .index dl.stats { padding: 3px 0 0; text-align: left; }
#outer #main .statistics .index dl.stats dt { color: var(--faded); }
#outer #main .statistics .index dl.stats dd { font-weight: 400; }
#outer #main .statistics .index dt > a { font-weight: 400; }
#outer #main .statistics .index dt > a:hover { text-decoration: underline; }
#outer #main .statistics .index .words, #outer #main .statistics span.fandom { font-size: 13px; font-weight: 400; }
#outer #main dl.subscription.index, #outer #main dl.index { display: block; margin: 14px 0; padding: 0; border: 0 solid var(--ink); box-shadow: none; }
#outer #main dl.index > dt { float: none; clear: none; width: auto; margin: 0; padding: 12px 16px 2px; border: none; font-size: 16px; line-height: 1.45; }
#outer #main dl.index > dt a:first-of-type { font-weight: 400; }
#outer #main dl.index > dt a:hover { text-decoration: underline; }
#outer #main dl.index > dd { float: none; clear: none; width: auto; margin: 0; padding: 2px 16px 12px; background: none; border-bottom: 0 solid var(--ink); }
#outer #main dl.index > dd:last-of-type { border-bottom: none; }
#outer #main dl.index > dd:after { content: none; }
#outer #main dl.subscription.index dd input[type="submit"] { background-color: rgba(0, 0, 0, 0); border: 0 solid var(--ink); color: var(--ink); font-family: "Palatino Linotype", Palatino, "Book Antiqua", "URW Palladio L", serif; font-weight: 400; letter-spacing: 0; }
#outer #main dl.subscription.index dd input[type="submit"]:hover { border-color: var(--red); }
#outer #main .splash:not(:where(#chapters .userstuff *)) { display: flex; flex-wrap: wrap; align-items: stretch; max-width: none; margin: 0; padding: 0 3px 3px 0; }
#outer #main .splash > .module { box-sizing: border-box; min-width: 0; float: none; width: auto; border: 0 solid var(--ink); }
#outer #main .splash h2.heading { font-size: 34px; }
#outer #main .splash h3.heading { display: flex; flex-wrap: wrap; align-items: baseline; justify-content: space-between; margin: 0 0 8px; border: none; color: var(--ink); }
#outer #main .splash span.link { float: none; }
#outer #main .splash span.link a { font-family: "Palatino Linotype", Palatino, "Book Antiqua", "URW Palladio L", serif; font-weight: 400; letter-spacing: 0; text-decoration: underline; text-underline-offset: 3px; }
#outer #main .splash p.note { margin: 0 0 12px; padding: 0; font-size: 15px; }
#outer #main .splash .favorite ul, #outer #main .splash .browse ul { display: flex; flex-wrap: wrap; float: none; width: auto; margin: 0 0 0 -2px; padding: 2px 0 0; }
#outer #main .splash .favorite li, #outer #main .splash .browse li { float: none; flex: 1 1 164px; width: auto; margin: -2px 0 0 -2px; padding: 0; }
#outer #main .splash .favorite li a, #outer #main .splash .browse li a, #outer #main .splash .favorite li:nth-of-type(odd) a { display: block; height: 100%; box-sizing: border-box; padding: 9px 13px; background: none; border: 0 solid var(--ink); font-weight: 400; line-height: 1.35; }
#outer #main .splash .favorite li a:hover, #outer #main .splash .favorite li a:focus, #outer #main .splash .browse li a:hover, #outer #main .splash .browse li a:focus { background: var(--board); color: var(--ink); }
#outer #main .splash .browse li a:before { content: none; }
#outer #main .splash .stats, #outer #main .splash .parent { margin: 0 0 12px; text-align: left; }
#outer #main .splash .account.module { margin: 16px 0 0; padding: 16px 20px; border: 0 solid var(--ink); border-radius: 0; background: none; }
#outer #main .splash .account .heading { margin: 0 0 6px; font-size: 16px; font-weight: 400; }
#outer #main .splash .account ul { margin: 0 0 10px 20px; }
#outer #main .splash .account li { margin: 0 0 3px; }
#outer #main .splash .account p { margin: 0 0 8px; }
#outer #main .splash .news li.post { border: none; border-top: 0 solid var(--ink); }
#outer #main .splash .news li.post:first-child { border-top: none; padding-top: 0; }
#outer #main .splash .news h4.heading { margin: 0; font-weight: 400; }
#outer #main .splash .news p.meta { font-family: "Palatino Linotype", Palatino, "Book Antiqua", "URW Palladio L", serif; }
#outer #main .splash .news blockquote { float: none; margin: 0; }
#outer #main .splash p.jump { margin: 6px 0 0; text-align: left; }
#outer #main .splash p.jump a { font-weight: 400; text-decoration: underline; text-underline-offset: 3px; }
#outer #main .splash .social ul { text-align: left; }
#outer #main .splash .social li { display: inline-block; }
#outer #main .splash .social li a { font-weight: 400; }
#outer #main .splash ul.comment { margin: 0; }
#outer #main .home .news.module { box-sizing: border-box; margin: 0 0 26px; padding: 26px 4% 18px; border: 0 solid var(--ink); }
#outer #main .admin .header h3.heading, #outer #main .news .header h3.heading { margin: 0 0 6px; font-size: 32px; text-align: left; }
#outer #main .news dl.meta { display: block; margin: 0 0 14px; padding: 0; background: none; border: none; }
#outer #main .news dl.meta > dt, #outer #main .news dl.meta > dd { display: inline; padding: 0; border: none; font-size: 14px; }
#outer #main .news dl.meta > dt { margin: 0 6px 0 0; }
#outer #main .news dl.meta > dd:after { content: "\A"; display: inline; white-space: pre; }
#outer #main .news dl.meta dd ul { display: inline; }
#outer #main .userstuff { font-size: 17px; line-height: 1.6; }
#outer #main.system .userstuff, #outer #main .news .userstuff { max-width: 46em; margin: 0; }
#outer #main.system .userstuff h3, #outer #main .news .userstuff h3 { margin: 1.6em 0 0.5em; padding: 0; font-size: 24px; }
#outer #main.errors { background: none; }
#outer #main.session { background: none; }
#outer #main form { clear: none; }
#outer #main fieldset { display: block; float: none; clear: none; box-sizing: border-box; width: auto; min-width: 0; margin: 0 0 30px; border: 0 solid var(--ink); border-radius: 0; box-shadow: none; }
#outer #main fieldset fieldset, #outer #main dd fieldset, #outer #main fieldset.actions, #outer #main .dynamic fieldset, #outer #main .toggled fieldset { margin: 0; padding: 0; background: none; border: none; }
#outer #main form.verbose legend, #outer #main .verbose form legend, #outer #main form.single legend { height: auto; width: auto; margin: 0; border: none; box-shadow: none; font-weight: 400; line-height: 1.2; opacity: 1; }
#outer #main form fieldset fieldset legend, #outer #main form.verbose fieldset fieldset legend, #outer #main form.verbose dd fieldset legend { position: absolute; width: 0; height: 0; padding: 0; background: none; font-size: 0; opacity: 0; overflow: hidden; }
#outer #main form.verbose legend a, #outer #main form.verbose legend a.action:not(.hidden) { padding: 0 0 0 12px; font-size: 14px; }
#outer #main form.verbose legend a.action:hover { background: none; text-decoration: underline; }
#outer #main form:not(.filters) dl:not(.stats):not(.index) { display: flex; flex-wrap: wrap; align-items: flex-start; float: none; width: auto; margin: 0; padding: 0; background: none; border: none; box-shadow: none; overflow: visible; }
#outer #main form:not(.filters) dl:not(.stats):not(.index) > dt { flex: 1 1 22%; float: none; clear: none; box-sizing: border-box; width: auto; min-width: 140px; margin: 0; padding: 10px 16px 4px 0; border: none; font-size: 15px; font-weight: 400; line-height: 1.4; }
#outer #main form:not(.filters) dl:not(.stats):not(.index) > dd { flex: 1 1 70%; float: none; clear: none; box-sizing: border-box; width: auto; min-width: 250px; margin: 0; padding: 4px 0 12px; border: none; color: var(--ink); }
#outer #main form:not(.filters) dl:not(.stats):not(.index) > dd.submit, #outer #main form:not(.filters) dl:not(.stats):not(.index) > dd + dd { flex: 1 1 100%; }
#outer #main form:not(.filters) dl:not(.stats):not(.index) > dt.landmark { flex: 0 0 0; min-width: 0; height: 0; padding: 0; }
#outer #main form:not(.filters) dl:not(.stats):not(.index) > dd.comment_form { flex: 1 1 100%; }
#outer #main form:not(.filters) dl:not(.stats):not(.index) > dt:has(> input[type="checkbox"]) { flex: 0 0 100%; min-width: 0; height: 0; padding: 0; overflow: visible; }
#outer #main form:not(.filters) dl:not(.stats):not(.index) > dt:has(> input[type="checkbox"]) input { margin-top: 7px; }
#outer #main form:not(.filters) dl:not(.stats):not(.index) > dt:has(> input[type="checkbox"]) + dd { flex: 1 1 100%; min-width: 0; margin: 0 0 0 32px; padding: 8px 0 10px; font-weight: 400; }
#outer #main form dd fieldset dl { font-weight: 400; }
#outer #main form dl.required, #outer #main form .required, #outer #main form dd.required { color: var(--ink); }
#outer #main p.required.notice { border: none; box-shadow: none; color: var(--red); }
#outer #main input[type="text"], #outer #main input[type="password"], #outer #main input[type="email"], #outer #main input[type="url"], #outer #main input[type="number"], #outer #main input[type="search"], #outer #main input.text, #outer #main select, #outer #main textarea { box-sizing: border-box; width: 100%; min-width: 0; max-width: 100%; height: 40px; margin: 0; background-color: var(--paper); border: 0 solid var(--ink); border-radius: 0; box-shadow: none; color: var(--ink); font-size: 16px; font-weight: 400; line-height: 1.4; vertical-align: middle; }
#outer #main select { width: auto; min-width: 120px; cursor: pointer; }
#outer #main select[multiple] { height: auto; }
#outer #main textarea { height: auto; min-height: 170px; padding: 12px 14px; font-weight: 400; }
#outer #main textarea.large { min-height: 420px; }
#outer #main input.number { width: 80px; }
#outer #main input:focus, #outer #main select:focus, #outer #main textarea:focus { background-color: var(--paper); }
#outer #main form .datetime select { width: auto; margin: 0 6px 6px 0; }
#outer #main input[type="checkbox"], #outer #main input[type="radio"], #outer #small_login input[type="checkbox"], #tos_prompt input[type="checkbox"] { -webkit-appearance: none; appearance: none; display: inline-block; box-sizing: border-box; flex: 0 0 auto; width: 20px; height: 20px; min-width: 0; margin: 0 7px 0 0; padding: 0; background-color: var(--paper); border: 0 solid var(--ink); border-radius: 0; box-shadow: none; vertical-align: -4px; cursor: pointer; }
#outer #main input[type="radio"] { border-radius: 50%; }
#outer #main input[type="checkbox"]:checked, #outer #small_login input[type="checkbox"]:checked, #tos_prompt input[type="checkbox"]:checked { background-image: linear-gradient(45deg, rgba(51, 41, 28, 0) 42%, var(--ink) 43%, var(--ink) 57%, rgba(51, 41, 28, 0) 58%), linear-gradient(-45deg, rgba(51, 41, 28, 0) 42%, var(--ink) 43%, var(--ink) 57%, rgba(51, 41, 28, 0) 58%); background-size: 80% 80%; background-position: 50% 50%; background-repeat: no-repeat; }
#outer #main form.filters input[type="checkbox"], #outer #main form.filters input[type="radio"] { position: absolute; width: 1px; height: 1px; margin: 0; border: none; opacity: 0; }
#outer #main form label { margin: 0; padding: 0; cursor: pointer; }
#outer #main form .actions label { padding: 7px 12px; }
#outer #main form ul:not(.actions):not(.autocomplete):not(.index) { margin: 0; padding: 0; }
#outer #main form :not(.actions) > li:not(.blurb):not(.comment):not(.added):not(.input) { margin: 0; padding: 4px 0; }
#outer #main form .actions li { padding: 0; }
#outer #main form li:not(.blurb):not(.comment):not(.added):not(.input):has(> input[type="checkbox"]), #outer #main form li:not(.blurb):not(.comment):not(.added):not(.input):has(> input[type="radio"]) { padding-left: 28px; text-indent: -28px; }
#outer #main form li fieldset, #outer #main form li .question { text-indent: 0; }
#outer #main form p { float: none; clear: none; margin: 0; padding: 6px 0; }
#outer #main form p.note, #outer #main form p.notes { padding: 0 0 10px; }
#outer #main form .footnote { float: none; margin: 0; padding: 4px 0 0; color: var(--faded); font-size: 13px; line-height: 1.45; text-align: left; }
#outer #main form .heading { margin: 0 0 8px; }
#outer #main form h4.heading { font-size: 18px; font-weight: 400; }
#outer #main form.simple dl, #outer #main form.login dl { max-width: 560px; }
#outer #main form blockquote.userstuff { margin: 0; padding: 0; background: none; border: none; box-shadow: none; }
#outer #main form span.warning { color: var(--red); font-size: 14px; }
#outer #main form fieldset.warnings, #outer #main dd.warning { font-weight: 400; }
#outer #main form.verbose .submit { text-align: right; }
#outer #main form fieldset > ul.actions { display: flex; flex-wrap: wrap; justify-content: flex-end; align-items: center; margin: 12px 0 0; }
#outer #main form fieldset > ul.actions > li:not(.hidden) { margin: 4px 0 4px 8px; }
#outer #main form fieldset > ul.actions input[type="submit"]:hover, #outer #main form fieldset > ul.actions input[type="submit"]:focus { background-color: var(--red); color: var(--paper); }
#outer #main form.inbox fieldset > ul.actions { justify-content: flex-start; margin: 0 0 0 -12px; }
#outer #main form.inbox fieldset > ul.actions > li:not(.hidden) { margin: 0; }
#outer #main form.inbox fieldset > ul.actions input[type="submit"] { background-color: rgba(0, 0, 0, 0); color: var(--ink); }
#outer #main ul.autocomplete:not(:where(#chapters .userstuff *)) { display: block; margin: 0; padding: 0; }
#outer #main li.added.tag { display: inline-block; margin: 0 6px 6px 0; padding: 4px 6px 4px 11px; border: 0 solid var(--ink); font-size: 14px; font-weight: 400; line-height: 1.4; }
#outer #main li.added.tag .delete, #outer #main li.added.tag .delete a { display: inline; margin: 0; padding: 0 4px; background: none; border: none; box-shadow: none; color: var(--ink); font-size: 16px; font-weight: 400; }
#outer #main ul.autocomplete li.input { display: block; margin: 0; padding: 0; }
#outer .autocomplete .dropdown { position: absolute; z-index: 60; width: auto; min-width: 220px; margin: 0; background: none; font-size: 15px; }
#outer .autocomplete .dropdown ul { margin: 0; padding: 4px 0; background: var(--paper); box-shadow: none; color: var(--ink); }
#outer .autocomplete .dropdown ul li, #outer #main form .autocomplete .dropdown ul li:not(.blurb):not(.comment):not(.added):not(.input) { display: block; margin: 0; padding: 7px 12px; color: var(--ink); cursor: pointer; }
#outer .autocomplete p.notice { margin: 0; padding: 7px 12px; background: var(--paper); font-size: 14px; }
#outer .tox.tox-tinymce { border: 0 solid var(--ink); border-radius: 0; }
#outer .tox .tox-toolbar, #outer .tox .tox-toolbar__primary, #outer .tox .tox-statusbar { background: var(--paper); border-color: var(--ink); }
#outer .tox .tox-tbtn:hover { background: var(--board); }
#outer span.symbol.question, #outer a.symbol:not(:where(#chapters .userstuff *)), #outer .symbol.question span { background: none; border: none; box-shadow: none; }
#outer #main span.question:not(:where(#chapters .userstuff *)) { display: inline-block; box-sizing: border-box; width: 18px; height: 18px; margin: 0 0 0 3px; padding: 0; background: var(--paper); border: 0 solid var(--ink); border-radius: 50%; color: var(--ink); font-family: "Palatino Linotype", Palatino, "Book Antiqua", "URW Palladio L", serif; font-size: 11px; font-weight: 400; line-height: 14px; letter-spacing: 0; text-align: center; vertical-align: 2px; }
#outer #main span.question span { padding: 0; }
#outer .LV_validation_message { position: static; display: block; margin: 6px 0 0; font-size: 14px; font-weight: 400; }
#outer .LV_invalid { border: none; border-radius: 0; box-shadow: none; }
#outer .LV_invalid:before { content: none; }
#outer #main input.LV_invalid_field, #outer #main textarea.LV_invalid_field { border-color: var(--red); }
#outer #main .notice:not(:where(#chapters .userstuff *)), #outer #main .flash.notice, #outer #main .comment_notice:not(:where(#chapters .userstuff *)), #outer #main .kudos_notice:not(:where(#chapters .userstuff *)), #outer #main ul.notes:not(:where(#chapters .userstuff *)), #outer #main .caution:not(:where(#chapters .userstuff *)), #outer #main .annotation:not(:where(#chapters .userstuff *)) { clear: none; margin: 0 0 20px; padding: 12px 24px; background-color: var(--tape); border: none; border-radius: 0; box-shadow: none; color: var(--ink); font-size: 15px; line-height: 1.5; background-image: conic-gradient(from 45deg at 0 50%, var(--paper) 0deg 90deg, rgba(255, 255, 255, 0) 90.6deg), conic-gradient(from 225deg at 100% 50%, var(--paper) 0deg 90deg, rgba(255, 255, 255, 0) 90.6deg); background-size: 6px 10px, 6px 10px; background-position: 0 0, 100% 0; background-repeat: repeat-y; }
#outer #main .error:not(:where(#chapters .userstuff *)), #outer #main .flash.error, #outer #main .flash.alert, #outer #main .comment_error:not(:where(#chapters .userstuff *)), #outer #main .kudos_error:not(:where(#chapters .userstuff *)) { clear: none; margin: 0 0 20px; padding: 12px 18px; background-color: var(--paper); background-image: linear-gradient(rgba(255, 255, 255, 0.55), rgba(255, 255, 255, 0.55)), url(https://i.postimg.cc/D03FXtH7/grain.png); background-size: 400px 400px; border: 0 solid var(--ink); border-radius: 0; box-shadow: none; color: var(--ink); font-size: 15px; line-height: 1.5; }
#outer #main .flash:empty:not(:where(#chapters .userstuff *)) { display: none; }
#outer #main .notice p, #outer #main .caution p, #outer #main .error p { margin: 0 0 6px; padding: 0; }
#outer #main .notice ul, #outer #main .caution ul, #outer #main .error ul, #outer #main ul.notes:not(:where(#chapters .userstuff *)) { margin: 4px 0 0; padding: 0 0 0 20px; }
#outer #main .notice li, #outer #main .caution li, #outer #main .error li { margin: 0; padding: 2px 0; }
#outer #main .notice a, #outer #main .caution a, #outer #main .error a { font-weight: 400; text-decoration: underline; text-underline-offset: 3px; }
#outer #main .error h4 { margin: 0 0 4px; font-weight: 400; }
#outer #main > h2.landmark + p.caution + ul.actions { display: flex; flex-wrap: wrap; justify-content: center; margin: 0 0 14px; }
#outer #main p.footnote:not(:where(#chapters .userstuff *)) { float: none; clear: none; font-size: 14px; text-align: left; }
#outer #main p.message.footnote { text-align: center; }
#outer #main table:not(:where(#chapters .userstuff *)) { width: 100%; margin: 0 0 24px; border: 0 solid var(--ink); border-collapse: collapse; }
#outer #main th:not(:where(#chapters .userstuff *)), #outer #main td:not(:where(#chapters .userstuff *)), #outer #main thead td { padding: 8px 12px; background: none; border: 0 solid var(--ink); font-size: 14px; line-height: 1.45; text-align: left; vertical-align: top; }
#outer #main thead, #outer #main tfoot { border: none; }
#outer #main thead th, #outer #main thead td { font-weight: 400; }
#outer #main thead th a { color: var(--paper); }
#outer #main tr:hover { background: none; border: none; }
#outer #main caption { height: auto; width: auto; padding: 0 0 6px; font-size: 15px; font-weight: 400; opacity: 1; text-align: left; }
#outer #main .ui-sortable li, #outer #main .ui-sortable li:hover { float: none; clear: none; width: auto; background: none; border: none; box-shadow: none; }
#outer #main form .ui-sortable > li:not(.blurb):not(.comment):not(.added):not(.input) { box-sizing: border-box; margin: 0 0 8px; padding: 10px 14px; background-color: var(--paper); background-image: linear-gradient(rgba(255, 255, 255, 0.55), rgba(255, 255, 255, 0.55)), url(https://i.postimg.cc/D03FXtH7/grain.png); background-size: 400px 400px; border: 0 solid var(--ink); }
#outer #main form .ui-sortable > li:not(.blurb):not(.comment):not(.added):not(.input):hover { background: var(--tape); }
#outer #main .ui-sortable input { width: 58px; margin: 0 10px 0 0; }
#outer #main .dynamic form, #outer #main .toggled form { box-sizing: border-box; margin: 14px 0; border: 0 solid var(--ink); box-shadow: none; }
#outer #main .toggled .post, #outer #main .dynamic .post { margin: 0; }
#outer #main p.close.actions { float: right; margin: 0; padding: 0; }
#outer #main p.close.actions a { padding: 0 10px 2px; font-size: 20px; line-height: 1.4; }
#modal-bg { background: rgba(51, 41, 28, 0.82); }
#modal { box-sizing: border-box; padding: 0 0 56px; box-shadow: none; color: var(--ink); }
#modal .content { padding: 26px 28px; border: none; font-size: 16px; line-height: 1.6; }
#modal .content a { color: var(--ink); text-decoration: underline; }
#modal .footer { height: 56px; padding: 0 28px; border-top: 0 solid var(--ink); line-height: 54px; }
#modal .footer .title { font-family: "Palatino Linotype", Palatino, "Book Antiqua", "URW Palladio L", serif; font-size: 14px; }
#modal .footer .action.modal-closer { right: 12px; background: var(--ink); font-family: "Palatino Linotype", Palatino, "Book Antiqua", "URW Palladio L", serif; font-weight: 400; }
#modal .footer .action.modal-closer:hover { background: var(--red); }
#modal.tall .content { bottom: 56px; }
#modal textarea { box-sizing: border-box; width: 100%; padding: 10px 12px; background: var(--paper); border: 0 solid var(--ink); border-radius: 0; box-shadow: none; color: var(--ink); font-family: "Palatino Linotype", Palatino, "Book Antiqua", "URW Palladio L", serif; font-size: 14px; }
.qtip-content { padding: 6px 10px; background: var(--ink); border: none; color: var(--paper); font-size: 13px; }
#ui-datepicker-div { padding: 12px; box-shadow: none; }
#tos_prompt { color: var(--ink); font-family: "Palatino Linotype", Palatino, "Book Antiqua", "URW Palladio L", serif; }
#tos_prompt .heading { padding: 18px 0; border-bottom: 0 solid var(--ink); color: var(--ink); font-size: 32px; }
#tos_prompt a { border: none; color: var(--ink); font-weight: 400; text-decoration: underline; text-underline-offset: 3px; }
#tos_prompt .confirmation { padding-left: 28px; text-indent: -28px; }
#tos_prompt .confirmation label { margin: 0; padding: 0; }
#outer #footer { position: relative; float: none; color: var(--ink); font-size: 14px; }
#outer #footer > ul { float: none; clear: none; display: flex; flex-wrap: wrap; box-sizing: border-box; width: auto; max-width: 1160px; margin: 0 auto; padding: 0; }
#outer #footer li.module { float: none; flex: 1 1 180px; width: auto; max-width: none; margin: 0 26px 22px 0; padding: 0; }
#outer #footer .heading { margin: 0 0 6px; color: var(--ink); line-height: 1.2; }
#outer #footer ul.menu { float: none; width: auto; margin: 0; padding: 0; }
#outer #footer li li { margin: 0; padding: 0; line-height: 1.75; }
#outer #footer form, #outer #footer form div { display: inline; }
#outer #footer a, #outer #footer button, #outer #footer input[type="submit"] { display: inline; width: auto; height: auto; padding: 0; background: none; border: none; box-shadow: none; color: var(--ink); font-family: "Palatino Linotype", Palatino, "Book Antiqua", "URW Palladio L", serif; font-size: 14px; font-weight: 400; line-height: 1.75; text-align: left; text-decoration: none; white-space: normal; cursor: pointer; }
#outer #footer a:hover, #outer #footer button:hover, #outer #footer input[type="submit"]:hover { color: var(--ink); text-decoration: underline; text-decoration-thickness: 2px; text-underline-offset: 3px; }
#outer #footer > ul:after { content: "please leave the box on the floor"; flex: 1 1 100%; margin: 12px 0 0; padding: 16px 0 0; border-top: 0 solid var(--ink); color: var(--ink); line-height: 1.1; }
#outer #main, #outer #main.dashboard { font-size: 16.5px; line-height: 1.55; }
#outer #main h2.heading { margin: 0 0 16px; padding: 0 0 14px; font-size: 38px; line-height: 1.15; background-image: url(https://i.postimg.cc/NMHBLgJK/line.png); background-size: 340px 12px; background-position: left bottom; background-repeat: no-repeat; }
#outer #main h3.heading { font-size: 27px; }
#outer #main .listbox:not(:where(#chapters .userstuff *)) { background: none; border: none; }
#outer #main .listbox > .heading, #outer #main .listbox > h3.heading, #outer #main .listbox > h4.heading, #outer #main .listbox > h5.heading { padding: 6px 0; background: none; font-size: 26px; font-style: italic; }
#outer #main .listbox .index { padding: 8px 0 14px; }
#outer #main .actions a:not(.hidden), #outer #main .actions button:not(.hidden), #outer #main .actions input[type="submit"], #outer #main .actions label { font-size: 16px; }
#outer #main .actions a:hover, #outer #main .actions a:focus, #outer #main .actions a:visited:hover, #outer #main .actions button:hover, #outer #main .actions input[type="submit"]:hover, #outer #main li.blurb .actions a:hover, #outer #main form.inbox fieldset > ul.actions input[type="submit"]:hover { background-color: rgba(0, 0, 0, 0); color: var(--ink); background-image: url(https://i.postimg.cc/SRbqMw3x/shapes.png); background-size: 100% 800%; background-position: 0 85.714%; background-repeat: no-repeat; }
#outer #main .actions span.current, #outer #main .actions a.current, #outer #main .actions a.current:visited { background-color: rgba(0, 0, 0, 0); color: var(--ink); background-image: url(https://i.postimg.cc/SRbqMw3x/shapes.png); background-size: 100% 800%; background-position: 0 0%; background-repeat: no-repeat; }
#outer #main li.blurb .actions a, #outer #main li.blurb ul.actions input[type="submit"], #outer #main li.blurb ul.actions button { font-size: 15px; text-decoration: none; }
#outer #main input[type="submit"], #outer #main p.submit a, #outer #main .submit button, #outer #main p.submit button, #outer #main dd.submit input, #outer #main fieldset button.action, #outer #main .submit.actions input[type="submit"], #outer #main p.submit.actions button, #outer #main form.filters dd.submit input[type="submit"], #outer #main form fieldset > ul.actions input[type="submit"] { padding: 11px 26px 12px; background-color: rgba(0, 0, 0, 0); border: none; color: var(--ink); font-size: 18px; font-style: italic; background-image: url(https://i.postimg.cc/SRbqMw3x/shapes.png); background-size: 100% 800%; background-position: 0 0%; background-repeat: no-repeat; }
#outer #main input[type="submit"]:hover, #outer #main input[type="submit"]:focus, #outer #main p.submit a:hover, #outer #main .submit button:hover, #outer #main dd.submit input:hover, #outer #main .submit.actions input[type="submit"]:hover, #outer #main p.submit.actions button:hover, #outer #main form.filters dd.submit input[type="submit"]:hover { background-color: rgba(0, 0, 0, 0); color: var(--ink); background-image: url(https://i.postimg.cc/SRbqMw3x/shapes.png); background-size: 100% 800%; background-position: 0 42.857%; background-repeat: no-repeat; }
#outer #main form.inbox fieldset > ul.actions input[type="submit"] { padding: 7px 12px; font-size: 16px; font-style: normal; background-image: none; }
#outer #main input[type="text"], #outer #main input[type="password"], #outer #main input[type="email"], #outer #main input[type="url"], #outer #main input[type="number"], #outer #main input[type="search"], #outer #main input.text, #outer #main select { background-color: rgba(0, 0, 0, 0); background-image: url(https://i.postimg.cc/NMHBLgJK/line.png); background-size: 100% 12px; background-position: left bottom; background-repeat: no-repeat; padding: 5px 4px; font-size: 17px; }
#outer #main textarea { border: 1px solid var(--ink); border-radius: 5px 14px 8px 18px; }
#outer #main input[type="checkbox"], #outer #main input[type="radio"] { width: 24px; height: 24px; background-color: rgba(0, 0, 0, 0); background-image: url(https://i.postimg.cc/5yW1CZTN/marks.png); background-size: 192px 96px; background-position: -72px -72px; background-repeat: no-repeat; }
#outer #main input[type="radio"] { background-position: -48px -72px; }
#outer #main input[type="checkbox"]:checked { background-image: url(https://i.postimg.cc/5yW1CZTN/marks.png), url(https://i.postimg.cc/5yW1CZTN/marks.png); background-size: 192px 96px; background-position: 0 -72px, -72px -72px; background-repeat: no-repeat; }
#outer #main fieldset { padding: 8px 0; background: none; }
#outer #main form.verbose legend, #outer #main .verbose form legend, #outer #main form.single legend { padding: 0; background: none; color: var(--ink); font-size: 25px; font-style: italic; }
#outer #main thead th, #outer #main thead td { background: none; color: var(--ink); font-style: italic; }
#outer #main table:not(:where(#chapters .userstuff *)) { background: none; }
#outer #main .index:has(> li.blurb) { column-gap: 46px; }
#outer #main li.blurb .header.module, #outer #main li.blurb blockquote.userstuff, #outer #main li.blurb ul.series, #outer #main li.blurb dl.stats, #outer #main li.blurb .user.module, #outer #main li.blurb p.type, #outer #main li.blurb li.short.blurb { margin: 0 0 8px; padding: 0; background: none; border: none; }
#outer #main li.blurb h4.heading { font-size: 16px; font-style: italic; }
#outer #main li.blurb h4.heading a:first-of-type { font-style: normal; line-height: 1.18; }
#outer #main li.blurb h5.heading { font-size: 16px; }
#outer #main li.blurb blockquote.userstuff { flex: 0 0 auto; font-size: 17px; line-height: 1.55; }
#outer #main li.blurb ul.required-tags span.text:before { font-size: 15px; font-style: italic; color: var(--faded); }
#outer #main li.blurb .header .datetime { font-size: 14px; font-style: italic; color: var(--faded); }
#outer #main li.blurb dl.stats dt { padding: 0; font-size: 13px; font-style: italic; }
#outer #main li.blurb dl.stats dd { padding: 15px 0 4px; font-size: 17px; }
#outer #main li.blurb ul.tags { margin: 2px 0 8px; font-size: 15px; }
#outer #main li.blurb ul.tags li.warnings a.tag, #outer #main li.blurb ul.tags li.relationships a.tag { background-image: linear-gradient(var(--shade), var(--shade)); background-size: 100% 42%; background-position: 0 88%; background-repeat: no-repeat; font-weight: 400; }
#outer #main .required-tags .rating:before, #outer #main .required-tags .warnings:before, #outer #main .required-tags .category:before, #outer #main .required-tags .complete-yes:before, #outer #main .required-tags .complete-no:before, #outer #main .required-tags .complete-no:after { content: none; }
#outer #main li.blurb p.status { top: 4px; right: 0; }
#outer #main li.blurb p.status > a > span:before { background: none; color: var(--ink); font-size: 16px; font-style: italic; padding: 3px 12px; }
#outer #dashboard, #outer #dashboard.own { background: none; }
#outer #dashboard a, #outer #dashboard span { font-size: 17px; }
#outer #dashboard a:hover, #outer #dashboard a:focus { background-image: url(https://i.postimg.cc/SRbqMw3x/shapes.png); background-size: 100% 800%; background-position: 0 85.714%; background-repeat: no-repeat; background-color: rgba(0, 0, 0, 0); }
#outer #dashboard span.current { background-color: rgba(0, 0, 0, 0); color: var(--ink); background-image: url(https://i.postimg.cc/SRbqMw3x/shapes.png); background-size: 100% 800%; background-position: 0 0%; background-repeat: no-repeat; }
#outer #dashboard ul + .landmark + ul, #outer #dashboard ul + ul { padding-top: 24px; background-image: url(https://i.postimg.cc/NMHBLgJK/line.png); background-size: 170px 8px; background-position: 9px 6px; background-repeat: no-repeat; }
#outer #main form.filters { background: none; padding: 0; }
#outer #main form.filters h4.heading { font-style: italic; }
#outer #main form.filters li { font-size: 16px; }
#outer #main form.filters .indicator:before, #outer #main form.filters input[type="radio"] + .indicator:before { border: none; border-radius: 0; background-color: rgba(0, 0, 0, 0); background-size: 168px 84px; background-position: -63px -63px; background-repeat: no-repeat; vertical-align: -5px; }
#outer #main form.filters input[type="radio"] + .indicator:before { background-position: -42px -63px; }
#outer #main form.filters input:checked + .indicator:before, #outer #main form.filters .exclude input:checked + .indicator:before { background-color: rgba(0, 0, 0, 0); border: none; box-shadow: none; background-size: 168px 84px; background-position: 0 -63px, -63px -63px; background-repeat: no-repeat; }
#outer #main form.filters input[type="radio"]:checked + .indicator:before { background-position: 0 -63px, -42px -63px; }
#outer #main form.filters .exclude input:checked + .indicator:before { background-position: -21px -63px, -63px -63px; }
#outer #main form.filters input:checked + .indicator + span { font-weight: 400; }
#outer #main .splash > .module { background: none; padding: 14px 26px 22px 0; margin: 0; }
#outer #main .splash h3.heading { font-size: 30px; }
#outer #main .splash span.link a { font-size: 16px; font-style: italic; }
#outer #main .splash .favorite li a, #outer #main .splash .browse li a, #outer #main .splash .favorite li:nth-of-type(odd) a { font-size: 17px; }
#outer #main .splash .favorite li a:hover, #outer #main .splash .browse li a:hover { background-color: rgba(0, 0, 0, 0); background-image: url(https://i.postimg.cc/SRbqMw3x/shapes.png); background-size: 100% 800%; background-position: 0 42.857%; background-repeat: no-repeat; }
#outer #main li.comment:not(:where(#chapters .userstuff *)), #outer #main .thread li.comment, #outer #main div.comment:not(:where(#chapters .userstuff *)) { margin: 14px 0 0; padding: 14px 0 22px; background: none; background-image: url(https://i.postimg.cc/NMHBLgJK/line.png); background-size: 100% 12px; background-position: left bottom; background-repeat: no-repeat; }
#outer #main li.comment.unread { border-left: none; }
#outer #main li.comment h4.byline { font-size: 21px; font-style: italic; font-weight: 400; }
#outer #main li.comment h4.byline .parent, #outer #main li.comment h4.byline .posted { font-size: 15px; }
#outer #main li.comment div.icon, #outer #main li.picture.blurb div.icon, #outer #main .primary.header > .icon { background: none; }
#outer #main li.comment div.icon a, #outer #main li.comment div.icon span, #outer #main li.comment div.icon img { background: none; border-radius: 42% 58% 51% 49%; }
#outer #main li.comment ul.actions a, #outer #main li.comment ul.actions label, #outer #main li.comment ul.actions button { font-size: 16px; }
#outer #main span.unread:not(:where(#chapters .userstuff *)), #outer #main span.replied:not(:where(#chapters .userstuff *)) { background: none; border: none; color: var(--ink); font-size: 16px; font-style: italic; background-image: url(https://i.postimg.cc/SRbqMw3x/shapes.png); background-size: 100% 800%; background-position: 0 42.857%; background-repeat: no-repeat; }
#outer #main dl.meta { background: none; }
#outer #main dl.meta > dt { font-size: 16px; font-style: italic; color: var(--faded); }
#outer #main dl.meta > dd { font-size: 17px; }
#outer #main dl.statistics > dd { font-size: 27px; }
#outer #main #stat_chart, #outer #main .statistics.chart { background: none; }
#outer #main ol.chapter.index, #outer #main ul.chapter.index { padding: 8px 0; background: none; }
#outer #main ol.chapter.index li { font-size: 20px; }
#outer #main ol.pagination a, #outer #main ol.pagination a:link, #outer #main ol.pagination a:visited, #outer #main ol.pagination span { font-size: 19px; }
#outer #work-skin.wrapper { padding: 0; background: none; border: none; }
#outer #workskin { padding: 0 5vw 40px; background: none; box-shadow: none; }
#outer #workskin > .preface:first-of-type h2.title { margin: 0; padding: 26px 0 0; background: none; }
#outer #workskin > .preface:first-of-type h3.byline { margin: 0; padding: 6px 0 22px; background: none; border: none; font-style: italic; font-size: 21px; background-image: url(https://i.postimg.cc/NMHBLgJK/line.png); background-size: 100% 12px; background-position: left bottom; background-repeat: no-repeat; }
#outer #workskin > .preface:first-of-type h2.title:before { content: none; }
#outer #workskin h2.title { font-size: 54px; }
#outer #workskin .chapter h3.title { padding: 6px 0 0; border: none; font-size: 29px; font-style: italic; }
#outer #workskin .preface .module h3.heading { font-size: 17px; font-style: italic; }
#outer .userstuff blockquote:not(:where(#chapters .userstuff *)), .userstuff blockquote { border-left: none; }
.userstuff hr, #outer #main .userstuff hr:not(:where(#chapters .userstuff *)) { width: 100%; height: 12px; margin: 34px 0; transform: none; background-color: rgba(0, 0, 0, 0); background-image: url(https://i.postimg.cc/NMHBLgJK/line.png); background-size: 320px 12px; background-position: center center; background-repeat: no-repeat; }
#outer #main #kudo_submit { border: none; color: var(--ink); font-style: italic; transform: none; }
#outer #main #kudo_submit:hover, #outer #main #kudo_submit:focus { background-color: rgba(0, 0, 0, 0); color: var(--ink); transform: none; }
#outer #main p.kudos:not(:where(#chapters .userstuff *)) { font-size: 19px; font-style: italic; }
#outer #main p.kudos:not(:where(#chapters .userstuff *)):before { content: "Kudos from"; font-size: 16px; }
#outer #main .notice:not(:where(#chapters .userstuff *)), #outer #main .flash.notice, #outer #main .error:not(:where(#chapters .userstuff *)), #outer #main .flash.error { padding: 14px 4px 24px; background: none; border: none; font-size: 17px; background-image: url(https://i.postimg.cc/NMHBLgJK/line.png); background-size: 100% 12px; background-position: left bottom; background-repeat: no-repeat; }
#outer #main .error h4 { font-size: 19px; font-style: italic; }
#outer #footer { background: none; }
#outer #footer .heading { font-style: italic; }
#outer #footer > ul:after { font-size: 34px; font-style: italic; }
#outer #main li.blurb p.status, #outer #main li.blurb li.short p.status { left: auto; }
#outer #main li.blurb p.status > a > span:before, #outer #main li.blurb p.status .rec:before { background-color: rgba(0, 0, 0, 0); background-image: url(https://i.postimg.cc/SRbqMw3x/shapes.png); background-size: 100% 800%; background-position: 0 42.857%; background-repeat: no-repeat; }
#outer .announcement .userstuff { padding: 12px 54px 16px 4px; background-color: rgba(0, 0, 0, 0); font-size: 17px; background-image: url(https://i.postimg.cc/NMHBLgJK/line.png); background-size: 100% 12px; background-position: left bottom; background-repeat: no-repeat; }
#outer .announcement .userstuff a { font-weight: 400; }
#outer .announcement .action, #outer .announcement .action:hover { background: none; color: var(--ink); }
#outer #main li.comment .userstuff { font-size: 17.5px; }
#outer #main form.filters dt > label, #outer #main form.filters dt.sort, #outer #main form.filters dt.search, #outer #main form.filters dt.autocomplete, #outer #main form.filters .range dt { font-size: 15.5px; }
#outer #greeting .user > li > a, #outer #header #login .user a { font-family: "Palatino Linotype", Palatino, "Book Antiqua", "URW Palladio L", serif; font-size: 16px; font-weight: 400; }
#outer #main.filtered > .index, #outer #main.filtered > form.inbox { flex: 6 1 440px; }
#outer #main.filtered > form.filters { flex: 1 1 190px; }
#outer #main form.filters dd.submit input[type="submit"] { max-width: 250px; margin: 0 auto; }
#outer #main .secondary:not(:where(#chapters .userstuff *)), #outer #main .work.navigation .secondary, #outer #main .work.navigation .download .secondary, #outer .autocomplete .dropdown ul, #outer .autocomplete p.notice, #modal, #ui-datepicker-div { border: 2px solid var(--ink); border-radius: 12px 22px 16px 28px; background-color: var(--paper); }
#outer #dashboard ul.secondary { border: none; }
#outer #header .menu li a:hover, #outer #header .menu li a:focus, #outer #main .secondary li a:hover, #outer #main .secondary li a:focus, #outer .autocomplete .dropdown ul li:hover, #outer .autocomplete .dropdown ul li.selected { background-color: rgba(0, 0, 0, 0); color: var(--ink); background-image: url(https://i.postimg.cc/SRbqMw3x/shapes.png); background-size: 100% 800%; background-position: 0 85.714%; background-repeat: no-repeat; }
#modal .footer .action.modal-closer, #outer #main .splash .account p.actions a, #outer #main > h2.landmark + p.caution + ul.actions li:first-child a { padding: 11px 26px 12px; background-color: rgba(0, 0, 0, 0); border: none; color: var(--ink); font-size: 18px; font-style: italic; line-height: 1.2; background-image: url(https://i.postimg.cc/SRbqMw3x/shapes.png); background-size: 100% 800%; background-position: 0 0%; background-repeat: no-repeat; }
#modal .footer .action.modal-closer { bottom: 5px; }
#modal .footer .action.modal-closer:hover, #outer #main .splash .account p.actions a:hover, #outer #main > h2.landmark + p.caution + ul.actions li:first-child a:hover { background-color: rgba(0, 0, 0, 0); color: var(--ink); background-image: url(https://i.postimg.cc/SRbqMw3x/shapes.png); background-size: 100% 800%; background-position: 0 42.857%; background-repeat: no-repeat; }
#outer #main p.close.actions a, #outer #main p.close.actions a:hover { background: none; color: var(--ink); }
#outer #main .dynamic form, #outer #main .toggled form { padding: 20px 0; }
#outer #main form.verbose legend a, #outer #main form.verbose legend a.action:not(.hidden), #outer #main form.verbose legend a.action:hover { color: var(--ink); }
#outer #main input[type="radio"]:checked { background-image: url(https://i.postimg.cc/5yW1CZTN/marks.png), url(https://i.postimg.cc/5yW1CZTN/marks.png); background-size: 192px 96px; background-position: 0 -72px, -48px -72px; background-repeat: no-repeat; }
#outer #small_login input[type="checkbox"] { width: 24px; height: 24px; background-color: rgba(0, 0, 0, 0); background-image: url(https://i.postimg.cc/5yW1CZTN/marks.png); background-size: 192px 96px; background-position: -72px -72px; background-repeat: no-repeat; }
#outer #small_login input[type="checkbox"]:checked { background-image: url(https://i.postimg.cc/5yW1CZTN/marks.png), url(https://i.postimg.cc/5yW1CZTN/marks.png); background-size: 192px 96px; background-position: 0 -72px, -72px -72px; background-repeat: no-repeat; }
#outer #main dl.subscription.index dd input[type="submit"] { padding: 9px 22px 11px; font-size: 16px; }
#outer #main dl.subscription.index dd input[type="submit"]:hover { background-color: rgba(0, 0, 0, 0); color: var(--ink); }
#outer #main li.added.tag .delete a:hover, #outer #main a:hover span.question, #outer #main li.blurb p.status .count a:hover { background: var(--shade); color: var(--ink); }
#outer .LV_invalid { padding: 11px 26px 12px 28px; background: none; color: var(--ink); font-size: 16px; font-style: italic; background-image: url(https://i.postimg.cc/SRbqMw3x/shapes.png); background-size: 100% 800%; background-position: 0 85.714%; background-repeat: no-repeat; }
#outer #main .comment_notice:not(:where(#chapters .userstuff *)), #outer #main .kudos_notice:not(:where(#chapters .userstuff *)), #outer #main ul.notes:not(:where(#chapters .userstuff *)), #outer #main .annotation:not(:where(#chapters .userstuff *)), #outer #main .comment_error:not(:where(#chapters .userstuff *)), #outer #main .kudos_error:not(:where(#chapters .userstuff *)) { padding: 14px 4px 22px; background: none; font-size: 17px; background-image: url(https://i.postimg.cc/NMHBLgJK/line.png); background-size: 100% 12px; background-position: left bottom; background-repeat: no-repeat; }
#outer #main ul.notes:not(:where(#chapters .userstuff *)) { padding-left: 24px; }
#outer #main .primary.header > .icon a img, #outer #main .primary.header > .icon > img { width: 82px; height: 82px; border-radius: 42% 58% 51% 49%; }
#tos_prompt .heading { background: none; font-style: italic; }
#share ul { display: flex; flex-wrap: wrap; column-gap: 12px; margin: 12px 0 0; padding: 0; list-style: none; }
#share ul li, #modal #share li, #outer #main #share li { margin: 0; padding: 0; list-style: none; background: none; }
#share textarea { box-sizing: border-box; width: 100%; height: 130px; padding: 12px 14px; border: 1px solid var(--ink); border-radius: 10px 16px 12px 20px; background: none; color: var(--ink); }
#share li a, #share li a:hover, #share li a:focus { display: block; margin: 0; padding: 0; border: none; background: none; color: var(--ink); text-decoration: none; }
#modal #share li a { text-decoration: none; }
#share li a .resp-sharing-button { display: flex; align-items: center; margin: 0; padding: 11px 28px 12px 24px; border: none; border-radius: 0; background-color: rgba(0, 0, 0, 0); box-shadow: none; color: var(--ink); font-family: "Palatino Linotype", Palatino, "Book Antiqua", "URW Palladio L", serif; font-size: 18px; font-style: italic; line-height: 1.2; background-image: url(https://i.postimg.cc/SRbqMw3x/shapes.png); background-size: 100% 800%; background-position: 0 0%; background-repeat: no-repeat; }
#share li a:hover .resp-sharing-button, #share li a:focus .resp-sharing-button { background-color: rgba(0, 0, 0, 0); background-image: url(https://i.postimg.cc/SRbqMw3x/shapes.png); background-size: 100% 800%; background-position: 0 42.857%; background-repeat: no-repeat; }
#share li a .resp-sharing-button__icon { display: block; margin: 0 8px 0 0; background: none; }
#share li a .resp-sharing-button__icon svg { display: block; width: 22px; height: 22px; margin: 0; fill: var(--ink); stroke: none; }
#outer #header h2.collections { padding: 10px 0 18px; border: none; background-color: rgba(0, 0, 0, 0); font-family: "Palatino Linotype", Palatino, "Book Antiqua", "URW Palladio L", serif; font-size: 2.1em; font-style: italic; font-weight: 400; background-image: url(https://i.postimg.cc/NMHBLgJK/line.png); background-size: 100% 12px; background-position: left bottom; background-repeat: no-repeat; }
#outer #small_login { border: 2px solid var(--ink); border-radius: 12px 22px 16px 28px; }
#outer #small_login label, #outer #small_login .footnote a, #outer #small_login input[type="text"], #outer #small_login input[type="password"] { font-family: "Palatino Linotype", Palatino, "Book Antiqua", "URW Palladio L", serif; font-size: 16px; font-weight: 400; }
#outer #small_login input[type="text"], #outer #small_login input[type="password"] { border: none; background-color: rgba(0, 0, 0, 0); background-image: url(https://i.postimg.cc/NMHBLgJK/line.png); background-size: 100% 12px; background-position: left bottom; background-repeat: no-repeat; }
#outer #small_login input[type="submit"] { padding: 11px 24px 12px; background-color: rgba(0, 0, 0, 0); color: var(--ink); font-family: "Palatino Linotype", Palatino, "Book Antiqua", "URW Palladio L", serif; font-size: 18px; font-style: italic; font-weight: 400; background-image: url(https://i.postimg.cc/SRbqMw3x/shapes.png); background-size: 100% 800%; background-position: 0 0%; background-repeat: no-repeat; }
#outer #small_login input[type="submit"]:hover { background-color: rgba(0, 0, 0, 0); background-image: url(https://i.postimg.cc/SRbqMw3x/shapes.png); background-size: 100% 800%; background-position: 0 42.857%; background-repeat: no-repeat; }
#outer #small_login .footnote { border-top: none; }
#outer #small_login, #outer #header .menu { background-color: var(--paper); background-image: linear-gradient(rgba(255, 255, 255, 0.55), rgba(255, 255, 255, 0.55)), url(https://i.postimg.cc/D03FXtH7/grain.png); background-size: 400px 400px; }
#outer #main .wrapper:has(> dl.statistics) { box-shadow: none; }
#outer #main .wrapper > dl.statistics { display: flex; flex-wrap: wrap; max-width: 560px; margin: 0 0 34px; padding: 0; background: none; border: none; }
#outer #main .wrapper > dl.statistics > dt, #outer #main .wrapper > dl.statistics > dd { box-sizing: border-box; flex: 0 0 160px; width: 160px; margin: 0; border: none; }
#outer #main .wrapper > dl.statistics > dt { position: relative; z-index: 0; height: 128px; padding: 78px 0 0 22px; font-size: 16.5px; font-style: italic; line-height: 1.2; }
#outer #main .wrapper > dl.statistics > dd { position: relative; z-index: 1; margin-left: -160px; padding: 27px 0 0 22px; font-size: 42px; line-height: 1.1; }
#outer #main .wrapper > dl.statistics > dt:before { content: ""; position: absolute; z-index: -1; left: 0; top: 40px; width: 104px; height: 52px; background-image: url(https://i.postimg.cc/SRbqMw3x/shapes.png); background-size: 100% 800%; background-position: 0 42.857%; background-repeat: no-repeat; }
#outer #main .wrapper > dl.statistics > dt:nth-of-type(3n+2):before { width: 132px; height: 46px; top: 46px; background-position: 0 57.143%; }
#outer #main .wrapper > dl.statistics > dt:nth-of-type(3n):before { width: 88px; height: 60px; background-position: 0 71.429%; }
#outer #main .wrapper > dl.statistics > dt.hits { order: -2; flex-basis: 100%; width: 100%; height: 192px; padding: 136px 0 0 46px; font-size: 21px; }
#outer #main .wrapper > dl.statistics > dd.hits { order: -1; flex-basis: 100%; width: 100%; margin-left: -100%; padding: 24px 0 0 42px; font-size: 98px; letter-spacing: -0.03em; }
#outer #main .wrapper > dl.statistics > dt.hits:before { left: 0; top: 62px; width: 240px; height: 102px; background-position: 0 57.143%; }
#outer #main .statistics.chart { position: relative; margin: 0 0 26px; padding: 0; border: none; background: none; }
#outer #main .statistics.chart rect[fill="#ffffff"], #outer #main .statistics.chart rect[fill="#cccccc"] { fill: rgba(0, 0, 0, 0); }
#outer #main .statistics.chart rect[fill="#993333"] { fill: var(--ink); filter: drop-shadow(-13px 0 0 #d8cd9f); }
#outer #main .statistics.chart rect[fill="#333333"] { fill: var(--ink); stroke: var(--ink); stroke-width: 1.4px; }
#outer #main .statistics.chart text { fill: var(--ink); font-family: "Palatino Linotype", Palatino, "Book Antiqua", "URW Palladio L", serif; font-style: italic; }
#outer #main .statistics.chart g:first-of-type > text { font-size: 25px; font-weight: 400; }
#outer #main .statistics.chart:after { content: ""; position: absolute; left: 19%; right: 19%; top: 19%; bottom: 20.4%; background-image: repeating-linear-gradient(124deg, var(--paper) 0 1.3px, rgba(0, 0, 0, 0) 1.8px 5px), repeating-linear-gradient(121deg, var(--paper) 0 1px, rgba(0, 0, 0, 0) 1.5px 13px), repeating-linear-gradient(127deg, var(--paper) 0 1.6px, rgba(0, 0, 0, 0) 2.1px 31px); }
#outer #main ul.statistics.index { display: flex; flex-wrap: wrap; column-gap: 72px; margin: 60px 0 0; padding: 0 33px 0 42px; }
#outer #main ul.statistics.index > li.listbox { flex: 1 1 280px; margin: 0 0 104px; padding: 16px 20px 8px; background-color: var(--paper); background-image: linear-gradient(rgba(255, 255, 255, 0.55), rgba(255, 255, 255, 0.55)), url(https://i.postimg.cc/D03FXtH7/grain.png); background-size: 400px 400px; background-position: 0 0; background-repeat: repeat; border: 1px solid rgba(0, 0, 0, 0); border-image: url(https://i.postimg.cc/gJZmrYS0/crate.png) 288 232 152 208 round; border-image-width: 89px 72px 47px 64px; border-image-outset: 55px 32px 22px 41px; }
#outer #main ul.statistics.index > .listbox > h5.heading { padding: 0 0 12px; font-size: 27px; font-style: normal; line-height: 1.2; background-image: url(https://i.postimg.cc/NMHBLgJK/line.png); background-size: 72% 12px; background-position: left bottom; background-repeat: no-repeat; }
#outer #main .statistics .listbox ul.index > li:not(.blurb):not(.listbox) { padding: 11px 0 5px; }
#outer #main .statistics .index li > dl > dt { font-size: 19px; line-height: 1.35; }
#outer #main .statistics .index .words { font-size: 15px; font-style: italic; color: var(--faded); }
#outer #main .statistics .index dl.stats dt { font-size: 14px; font-style: italic; white-space: nowrap; }
#outer #main .statistics .index dl.stats dd { margin: 0 9px 0 2px; font-size: 16px; }
#outer #main .splash .favorite ul { margin: 8px 0 0 -8px; padding: 0; }
#outer #main .splash .favorite ul > li { flex: 1 1 142px; max-width: 250px; margin: 0; }
#outer #main .splash .favorite ul li a:not(.current) { display: flex; align-items: center; justify-content: center; min-height: 104px; padding: 14px 20px; border: none; font-size: 18.5px; line-height: 1.22; text-align: center; background-color: rgba(0, 0, 0, 0); background-image: url(https://i.postimg.cc/SRbqMw3x/shapes.png), url(https://i.postimg.cc/SRbqMw3x/shapes.png); background-size: 0 0, 100% 800%; background-position: 0 14.286%, 0 42.857%; background-repeat: no-repeat; }
#outer #main .splash .favorite ul li:nth-child(3n+2) a:not(.current) { background-position: 0 0, 0 71.429%; }
#outer #main .splash .favorite ul li:nth-child(3n) a:not(.current) { background-position: 0 28.571%, 0 57.143%; }
#outer #main .splash .favorite ul li a:not(.current):hover, #outer #main .splash .favorite ul li a:not(.current):focus { background-size: 100% 800%, 100% 800%; }
#outer #main .splash > .messages { padding: 14px 26px 20px 0; }
#outer #main .splash .messages ul.comment { margin: 14px 0 30px 24px; padding: 34px 48px 28px 38px; background-color: var(--paper); background-image: linear-gradient(rgba(255, 255, 255, 0.55), rgba(255, 255, 255, 0.55)), url(https://i.postimg.cc/D03FXtH7/grain.png); background-size: 400px 400px; background-position: 0 0; background-repeat: repeat; border: 1px solid rgba(0, 0, 0, 0); border-image: url(https://i.postimg.cc/Hn1HyfRL/tray.png) 184 round; border-image-width: 74px 74px 74px 74px; border-image-outset: 6px 6px 26px 26px; }
#outer #main .splash .messages li.comment { margin: 0; padding: 4px 0 14px; }
#outer #main .splash .messages li.comment:last-child { background-image: none; padding-bottom: 0; }
#outer #main .splash .messages li.comment div.icon { top: 4px; right: 0; }
#outer #main .splash > .readings { margin-bottom: 30px; padding: 34px 28px 30px 36px; border: 1px solid rgba(0, 0, 0, 0); border-image: url(https://i.postimg.cc/x8VYzWhq/wash.png) 144 fill round; border-image-width: 96px; }
#outer #main .splash > .readings p.note, #outer #main .splash .readings li.blurb dl.stats dt, #outer #main .splash .readings li.blurb .datetime, #outer #main .splash .readings li.blurb ul.required-tags span.text:before { color: var(--ink); }
#outer #main .splash .readings li.blurb ul.tags li.warnings a.tag, #outer #main .splash .readings li.blurb ul.tags li.relationships a.tag { background-image: linear-gradient(rgba(255, 255, 255, 0.6), rgba(255, 255, 255, 0.6)); }
#outer #main .splash .readings h3 .title { font-size: 36px; }
#outer #main .splash .readings li.blurb .user.module { margin: 6px 0 0; }
#outer #main .splash .readings li.blurb h4.viewed { font-size: 15px; font-style: italic; }
#outer #main .splash .readings li.blurb .required-tags .rating:before, #outer #main .splash .readings li.blurb .required-tags .warnings:before, #outer #main .splash .readings li.blurb .required-tags .category:before, #outer #main .splash .readings li.blurb ul.required-tags li:has(.iswip):before { content: none; }
#outer #main .splash .readings ol.index > li.blurb:after { content: none; }
#outer #main .splash .readings ol.index { display: flex; column-gap: 40px; }
#outer #main .splash .readings ol.index > li.blurb { flex: 1 1 260px; margin: 0; padding: 0 0 16px; background-image: none; }
#outer #main .index:has(> li.blurb) { display: block; }
#outer #main li.blurb:not(:where(#chapters .userstuff *)) { min-height: 230px; box-sizing: content-box; margin: 14px 0 24px; padding: 0 0 52px 78px; background: none; }
#outer #main li.blurb:not(:where(#chapters .userstuff *)):after, #outer #main li.mystery.blurb:after { content: ""; display: block; position: absolute; left: 0; right: 0; bottom: 0; width: auto; height: 40px; visibility: visible; background-image: url(https://i.postimg.cc/MTQqXWPc/lines.png); background-size: 640px 256px; background-position: 20% -128px; background-repeat: no-repeat; }
#outer #main li.blurb:nth-of-type(even):not(:where(#chapters .userstuff *)):after { background-position: 38% -128px; }
#outer #main li.blurb h4.heading a:first-of-type { padding: 0; font-size: 31px; }
#outer #main li.blurb h4.heading a:first-of-type:hover { text-decoration: none; background-image: linear-gradient(var(--shade), var(--shade)); background-size: 100% 40%; background-position: 0 86%; background-repeat: no-repeat; }
#outer #main li.blurb blockquote.userstuff { max-width: 44em; }
#outer #main li.blurb .required-tags .rating:before, #outer #main li.blurb .required-tags .warnings:before, #outer #main li.blurb .required-tags .category:before, #outer #main li.blurb ul.required-tags li:has(.iswip):before, #outer #main li.blurb ul.required-tags li:has(.external-work):before { position: absolute; }
#outer #main li.blurb .required-tags .rating:before { left: 0px; top: 4px; bottom: auto; }
#outer #main li.blurb .required-tags .warnings:before { left: 0px; top: 60px; bottom: auto; }
#outer #main li.blurb .required-tags .category:before { left: 0px; top: 116px; bottom: auto; }
#outer #main li.blurb ul.required-tags li:has(.iswip):before, #outer #main li.blurb ul.required-tags li:has(.external-work):before { left: 0px; top: 172px; bottom: auto; }
#outer #main ol.pagination { display: flex; flex-wrap: wrap; align-items: flex-end; margin: 0 0 20px; }
#outer #main ol.pagination.actions > li:not(.hidden) { flex: 0 0 auto; width: 84px; padding: 0; }
#outer #main ol.pagination.actions > li:not(.hidden):has(> .gap) { width: 44px; }
#outer #main ol.pagination.actions > li:not(.hidden) > span.gap { width: 44px; }
#outer #main ol.pagination.actions > li.previous:not(.hidden), #outer #main ol.pagination.actions > li.next:not(.hidden) { width: auto; }
#outer #main ol.pagination.actions li a:not(.hidden), #outer #main ol.pagination.actions li span { display: block; box-sizing: border-box; width: 84px; height: 100px; padding: 71px 0 0; font-size: 20px; line-height: 1.3; text-align: center; background-color: rgba(0, 0, 0, 0); background-image: url(https://i.postimg.cc/5yW1CZT0/turn.png); background-size: 1200% 70px; background-position: 0 0; background-repeat: no-repeat; opacity: 0.7; transition: opacity 0.15s ease; }
#outer #main ol.pagination.actions li:nth-child(3) a:not(.hidden) { background-position: 9.091% 0; }
#outer #main ol.pagination.actions li:nth-child(4) a:not(.hidden) { background-position: 18.182% 0; }
#outer #main ol.pagination.actions li:nth-child(5) a:not(.hidden) { background-position: 27.273% 0; }
#outer #main ol.pagination.actions li:nth-child(6) a:not(.hidden) { background-position: 45.455% 0; }
#outer #main ol.pagination.actions li:nth-child(7) a:not(.hidden) { background-position: 54.545% 0; }
#outer #main ol.pagination.actions li:nth-child(8) a:not(.hidden) { background-position: 63.636% 0; }
#outer #main ol.pagination.actions li:nth-child(9) a:not(.hidden) { background-position: 72.727% 0; }
#outer #main ol.pagination.actions li:nth-child(10) a:not(.hidden) { background-position: 81.818% 0; }
#outer #main ol.pagination.actions li:nth-child(11) a:not(.hidden) { background-position: 90.909% 0; }
#outer #main ol.pagination.actions li:nth-child(n+12) a:not(.hidden) { background-position: 100.000% 0; }
#outer #main ol.pagination.actions li a:hover:not(.hidden), #outer #main ol.pagination.actions li a:focus:not(.hidden) { opacity: 1; background-color: rgba(0, 0, 0, 0); background-image: url(https://i.postimg.cc/5yW1CZT0/turn.png); background-size: 1200% 70px; }
#outer #main ol.pagination.actions li span.current:not(.hidden), #outer #main ol.pagination.actions li a.current:not(.hidden) { width: 124px; height: 132px; margin: 0 -10px 0 -8px; padding: 98px 0 0; opacity: 1; font-size: 26px; background-color: var(--paper); background-image: url(https://i.postimg.cc/pTFRy2Gp/cat.gif), linear-gradient(rgba(255, 255, 255, 0.55), rgba(255, 255, 255, 0.55)), url(https://i.postimg.cc/D03FXtH7/grain.png); background-size: 124px 103px, 400px 400px, 400px 400px; background-position: 0 0, 0 0, 0 0; background-repeat: no-repeat, repeat, repeat; background-blend-mode: darken, normal, normal; }
#outer #main ol.pagination.actions li span.gap:not(.current) { background-image: none; }
#outer #main ol.pagination.actions li.previous span:not(.hidden), #outer #main ol.pagination.actions li.previous a:not(.hidden), #outer #main ol.pagination.actions li.next span:not(.hidden), #outer #main ol.pagination.actions li.next a:not(.hidden) { width: auto; padding: 71px 12px 0; background-image: none; font-style: italic; opacity: 1; }
#outer #main ol.pagination.actions li.previous span.disabled:not(.hidden), #outer #main ol.pagination.actions li.next span.disabled:not(.hidden) { color: var(--faded); }
#outer #main form.inbox li.comment { margin: 12px 0 0; padding: 26px 30px 28px 34px; }
#outer #main form.inbox li.comment.unread { margin: 14px 0 12px; background-image: none; border: 1px solid rgba(0, 0, 0, 0); border-image: url(https://i.postimg.cc/x8VYzWhq/wash.png) 144 fill round; border-image-width: 72px; }
#outer #main form.inbox li.comment.unread h4.byline .parent, #outer #main form.inbox li.comment.unread h4.byline .posted { color: var(--ink); }
#outer #main form.inbox li.comment div.icon { top: 26px; right: 34px; }
#outer #main form.inbox li.comment span.unread { background-image: url(https://i.postimg.cc/SRbqMw3x/shapes.png); background-size: 100% 800%; background-position: 0 0; padding: 4px 18px 5px; }
#outer #main form.inbox li.comment span.replied { padding: 4px 18px 5px; }
#outer #main li.bookmark.blurb .user.module { max-width: 760px; margin: 16px 0 6px -26px; padding: 18px 34px 16px 33px; border: 1px solid rgba(0, 0, 0, 0); border-image: url(https://i.postimg.cc/x8VYzWhq/wash.png) 144 fill round; border-image-width: 72px; }
#outer #main li.bookmark.blurb .user h5.byline { font-size: 16px; font-style: italic; }
#outer #main li.bookmark.blurb .user p.datetime, #outer #main li.bookmark.blurb .user h6.meta, #outer #main li.bookmark.blurb .user ul.meta { font-size: 15px; font-style: italic; }
#outer #main li.bookmark.blurb .user blockquote.userstuff { margin: 6px 0 2px; padding: 0; border: none; font-family: "Palatino Linotype", Palatino, "Book Antiqua", "URW Palladio L", serif; font-size: 23px; line-height: 1.35; }
#outer #main li.bookmark.blurb > .header.module { padding-right: 74px; }
#outer #main li.bookmark.blurb p.status .count { display: none; }
#outer #main li.bookmark.blurb p.status > a > span.rec:before, #outer #main li.bookmark.blurb p.status > a > span.private:before { content: ""; width: 54px; height: 54px; margin: -6px 0 0; padding: 0; background-image: url(https://i.postimg.cc/5yW1CZTN/marks.png); background-size: 432px 216px; background-position: -378px -108px; background-repeat: no-repeat; }
#outer #main li.bookmark.blurb p.status > a > span.private:before { background-position: -216px -108px; }
#outer #main .bookmark.index:has(> li.short) { display: flex; flex-wrap: wrap; }
#outer #main .bookmark.index > li.blurb { flex: 1 1 100%; }
#outer #main .bookmark.index > li.short.blurb { display: flex; flex-flow: row wrap; align-items: baseline; min-height: 0; margin: 0; padding: 12px 0 22px; background-image: url(https://i.postimg.cc/NMHBLgJK/line.png); background-size: 100% 12px; background-position: left bottom; background-repeat: no-repeat; }
#outer #main .bookmark.index > li.short.blurb:after { content: none; }
#outer #main .bookmark.index > li.short .header.module { position: static; order: 0; flex: 1 1 34%; min-width: 230px; margin: 0; }
#outer #main .bookmark.index > li.short h5.byline { font-size: 0; }
#outer #main .bookmark.index > li.short h5.byline a { font-size: 25px; font-style: italic; line-height: 1.3; }
#outer #main .bookmark.index > li.short p.datetime { font-size: 15px; font-style: italic; }
#outer #main .bookmark.index > li.short blockquote.userstuff { order: 1; flex: 1 1 64%; min-width: 230px; box-sizing: border-box; margin: 0; padding: 0 80px 0 0; font-family: "Palatino Linotype", Palatino, "Book Antiqua", "URW Palladio L", serif; font-size: 19px; }
#outer #main .bookmark.index > li.short h6.meta { order: 2; flex: 0 0 auto; margin: 4px 6px 0 0; font-size: 15px; font-style: italic; }
#outer #main .bookmark.index > li.short ul.meta { order: 3; flex: 1 1 auto; margin: 4px 0 0; font-size: 15px; }
#outer #main .bookmark.index > li.short p.status { top: 4px; right: 0; }
#outer #main #work-skin.wrapper { box-sizing: border-box; width: 100%; max-width: 1010px; margin: 0 auto; padding: 8px 0 44px 10px; }
#outer #main #workskin { box-sizing: border-box; width: 100%; max-width: none; margin: 0; padding: 44px 35px 48px 25px; background-color: var(--paper); background-image: linear-gradient(rgba(255, 255, 255, 0.55), rgba(255, 255, 255, 0.55)), url(https://i.postimg.cc/D03FXtH7/grain.png); background-size: 400px 400px; background-position: 0 0; background-repeat: repeat; border: 1px solid rgba(0, 0, 0, 0); border-image: url(https://i.postimg.cc/Hn1HyfRL/tray.png) 184 round; border-image-width: 66px 66px 66px 66px; border-image-outset: 6px 6px 23px 23px; }
#outer #main #workskin > * { padding-left: 2.2vw; padding-right: 1.2vw; }
#outer #main ol.chapter.index { padding: 0; }
#outer #main ol.chapter.index li { position: relative; box-sizing: border-box; min-height: 78px; padding: 13px 0 14px 88px; border: none; }
#outer #main ol.chapter.index li:before { content: ""; position: absolute; left: 0; top: 0; width: 72px; height: 72px; background-image: url(https://i.postimg.cc/5yW1CZTN/marks.png); background-size: 576px 288px; background-position: -360px -216px; background-repeat: no-repeat; }
#outer #main ol.chapter.index li:nth-child(2n):before { background-position: -360px -216px; transform: rotate(80deg); }
#outer #main ol.chapter.index li:last-child:before { background-position: 0 -144px; transform: none; }
#outer #main ol.chapter.index a { font-size: 25px; line-height: 1.25; }
#outer #main ol.chapter.index .datetime { display: block; font-size: 16px; font-style: italic; color: var(--faded); }
#outer #main li.comment div.icon, #outer #main li.picture.blurb div.icon { right: 0; top: 8px; width: 96px; height: 96px; padding: 0; }
#outer #main li.comment div.icon a, #outer #main li.picture.blurb div.icon a { position: relative; display: block; width: 96px; height: 96px; border-radius: 0; }
#outer #main li.comment div.icon a img, #outer #main li.picture.blurb div.icon a img { position: absolute; left: 14px; top: 5px; width: 79px; height: 79px; border-radius: 50%; }
#outer #main li.comment div.icon a:after, #outer #main li.picture.blurb div.icon a:after { content: ""; position: absolute; left: 0; right: 0; top: 0; bottom: 0; background-image: url(https://i.postimg.cc/zvY5g96z/rounds.png); background-size: 100% 400%; background-position: 0 33.333%; background-repeat: no-repeat; }
#outer #main .primary.header > .icon { width: 124px; height: 124px; padding: 0; }
#outer #main .primary.header > .icon a { position: relative; display: block; width: 124px; height: 124px; }
#outer #main .primary.header > .icon a img { position: absolute; left: 18px; top: 6px; width: 102px; height: 102px; border-radius: 50%; }
#outer #main .primary.header > .icon a:after { content: ""; position: absolute; left: 0; right: 0; top: 0; bottom: 0; background-image: url(https://i.postimg.cc/zvY5g96z/rounds.png); background-size: 100% 400%; background-position: 0 33.333%; background-repeat: no-repeat; }
#outer #main .notice:not(:where(#chapters .userstuff *)), #outer #main .flash.notice:not(:empty), #outer #main .flash.error:not(:empty), #outer #main #error.error:not(:empty) { position: relative; z-index: 0; margin: 0 0 16px; padding: 25px 9% 25px 92px; background-color: rgba(0, 0, 0, 0); font-size: 18px; background-image: url(https://i.postimg.cc/SRbqMw3x/shapes.png); background-size: 100% 800%; background-position: 0 85.714%; background-repeat: no-repeat; }
#outer #main .notice:not(:where(#chapters .userstuff *)):before, #outer #main .flash.error:before, #outer #main #error.error:before { content: ""; display: block; position: absolute; left: 20px; top: 50%; width: 58px; height: 58px; margin: -29px 0 0; background-image: url(https://i.postimg.cc/5yW1CZTN/marks.png); background-size: 464px 232px; background-repeat: no-repeat; background-position: -290px 0; }
#outer #main .flash.error:before, #outer #main #error.error:before { background-position: -406px 0; }
#outer #main .caution.notice:not(:where(#chapters .userstuff *)):before { background-position: -348px 0; }
#outer #main .error h4 { color: var(--ink); }
#outer #main p.required.notice, #outer #main .autocomplete p.notice { margin: 0 0 8px; padding: 0; background: none; font-size: 15px; font-style: italic; }
#outer #main .autocomplete p.notice { padding: 7px 12px; }
#outer #main p.required.notice:before, #outer #main .autocomplete p.notice:before { content: none; }
#outer #main li.blurb .required-tags .rating:before, #outer #main li.blurb .required-tags .warnings:before, #outer #main li.blurb .required-tags .category:before, #outer #main li.blurb ul.required-tags li:has(.iswip):before, #outer #main li.blurb ul.required-tags li:has(.external-work):before { content: ""; box-sizing: border-box; width: 54px; height: 54px; border: none; background-color: rgba(0, 0, 0, 0); background-image: url(https://i.postimg.cc/5yW1CZTN/marks.png); background-size: 432px 216px; background-repeat: no-repeat; }
#outer #main li.blurb .required-tags .rating-general-audience:before { background-position: 0px 0px; }
#outer #main li.blurb .required-tags .rating-teen:before { background-position: -54px 0px; }
#outer #main li.blurb .required-tags .rating-mature:before { background-position: -108px 0px; }
#outer #main li.blurb .required-tags .rating-explicit:before { background-position: -162px 0px; }
#outer #main li.blurb .required-tags .rating-notrated:before { background-position: -216px 0px; }
#outer #main li.blurb .required-tags .warning-no:before { background-position: -270px 0px; }
#outer #main li.blurb .required-tags .warning-choosenotto:before { background-position: -324px 0px; }
#outer #main li.blurb .required-tags .warning-yes:before { background-position: -378px 0px; }
#outer #main li.blurb .required-tags .category-femslash:before { background-position: 0px -54px; }
#outer #main li.blurb .required-tags .category-het:before { background-position: -54px -54px; }
#outer #main li.blurb .required-tags .category-gen:before { background-position: -108px -54px; }
#outer #main li.blurb .required-tags .category-slash:before { background-position: -162px -54px; }
#outer #main li.blurb .required-tags .category-multi:before { background-position: -216px -54px; }
#outer #main li.blurb .required-tags .category-other:before { background-position: -270px -54px; }
#outer #main li.blurb .required-tags .category-none:before { background-position: -324px -54px; }
#outer #main li.blurb ul.required-tags li:has(.complete-yes):before { background-position: -378px -54px; }
#outer #main li.blurb ul.required-tags li:has(.complete-no):before { background-position: 0px -108px; }
#outer #main li.blurb ul.required-tags li:has(.external-work):before { background-position: -54px -108px; }
#outer #dashboard, #outer #dashboard.own { position: relative; margin-top: 116px; margin-left: 38px; margin-right: 26px; margin-bottom: 46px; padding: 12px 2px 4px; background-color: var(--paper); background-image: linear-gradient(rgba(255, 255, 255, 0.55), rgba(255, 255, 255, 0.55)), url(https://i.postimg.cc/D03FXtH7/grain.png); background-size: 400px 400px; background-position: 0 0; background-repeat: repeat; border: 1px solid rgba(0, 0, 0, 0); border-image: url(https://i.postimg.cc/gJZmrYS0/crate.png) 288 232 152 208 round; border-image-width: 89px 72px 47px 64px; border-image-outset: 55px 32px 22px 41px; }
#outer #dashboard:before { content: ""; position: absolute; left: 50%; bottom: 100%; width: 158px; height: 100px; margin: 0 0 1px -92px; background-image: url(https://i.postimg.cc/5yW1CZT0/turn.png); background-size: 1200% 132px; background-position: 45.455% 0; background-repeat: no-repeat; }
#outer #dashboard li > a, #outer #dashboard li > span.current { padding: 5px 12px; font-size: 17px; line-height: 1.35; }
#outer #dashboard li > span.current { font-style: italic; background-image: url(https://i.postimg.cc/SRbqMw3x/shapes.png); background-size: 100% 800%; background-position: 0 85.714%; background-repeat: no-repeat; }
#outer #main form.filters li { padding: 0; }
#outer #main form.filters li label { padding: 7px 14px 7px 12px; font-size: 17px; line-height: 24px; }
#outer #main form.filters li label:hover { background-image: linear-gradient(var(--shade), var(--shade)); background-size: 100% 2px; background-position: 0 90%; background-repeat: no-repeat; }
#outer #main form.filters .indicator:before, #outer #main form.filters input[type="radio"] + .indicator:before, #outer #main form.filters input:checked + .indicator:before, #outer #main form.filters .exclude input:checked + .indicator:before { width: 0; height: 21px; margin: 0; background-image: none; }
#outer #main form.filters li label:has(input:checked) { background-image: url(https://i.postimg.cc/SRbqMw3x/shapes.png); background-size: 100% 800%; background-position: 0 85.714%; background-repeat: no-repeat; }
#outer #main form.filters .exclude li label:has(input:checked) { background-image: url(https://i.postimg.cc/NMHBLgJK/line.png), url(https://i.postimg.cc/NMHBLgJK/line.png); background-size: 94% 12px; background-position: left 0 top 14px, left 0 bottom 12px; background-repeat: no-repeat; }
#outer #main form.filters .expander { padding: 9px 0 11px; font-size: 18px; background-image: url(https://i.postimg.cc/NMHBLgJK/line.png); background-size: 100% 12px; background-position: left bottom; background-repeat: no-repeat; }
#outer #main form.filters h4.heading { font-size: 27px; }
#outer #main img[alt="(Restricted)"], #outer #main li.blurb h4.heading img[alt="(Restricted)"] { box-sizing: content-box; width: 0; height: 0; margin: -8px 0 0 7px; padding: 0 40px 40px 0; background-image: url(https://i.postimg.cc/5yW1CZTN/marks.png); background-size: 320px 160px; background-position: -160px -80px; background-repeat: no-repeat; vertical-align: -12px; }
#outer .userstuff hr, .userstuff hr { width: 100%; margin: 24px 0; border: none; background-color: rgba(0, 0, 0, 0); background-image: url(https://i.postimg.cc/MTQqXWPc/lines.png); background-size: 480px 192px; background-position: 50% -64px; background-repeat: no-repeat; height: 32px; }
#outer #main #kudo_submit { box-sizing: border-box; width: 146px; height: 146px; margin: 0 14px; padding: 0 0 18px 16px; font-size: 23px; text-align: center; background-color: rgba(0, 0, 0, 0); background-image: url(https://i.postimg.cc/zvY5g96z/rounds.png); background-size: 100% 400%; background-position: 0 33.333%; background-repeat: no-repeat; }
#outer #main #kudo_submit:hover, #outer #main #kudo_submit:focus { background-image: url(https://i.postimg.cc/zvY5g96z/rounds.png); background-size: 100% 400%; background-position: 0 100%; background-repeat: no-repeat; }
#outer #main #feedback > ul.actions li:first-child a:not(.hidden) { padding: 4px 18px; text-align: center; font-size: 18px; font-style: italic; }
#outer #main #feedback > ul.actions li:first-child a:not(.hidden):before { content: ""; display: block; width: 64px; height: 64px; margin: 0 auto; background-image: url(https://i.postimg.cc/5yW1CZTN/marks.png); background-size: 512px 256px; background-position: -320px -128px; background-repeat: no-repeat; }
.userstuff a, .userstuff a:link, .userstuff a:visited { text-decoration: none; background-image: linear-gradient(#d8cd9f, #d8cd9f); background-size: 100% 26%; background-position: 0 92%; background-repeat: no-repeat; transition: background-size 0.2s ease; }
.userstuff a:hover, .userstuff a:visited:hover, .userstuff a:focus { color: var(--ink); background-size: 100% 88%; }
#outer ::selection { background: #d8cd9f; color: var(--ink); }
#chapters :where(div.userstuff) > p:first-of-type:first-letter { float: left; margin: 4px 12px 0 0; padding: 4px 16px 6px 18px; font-family: "Palatino Linotype", Palatino, "Book Antiqua", "URW Palladio L", serif; font-size: 72px; font-style: italic; line-height: 62px; background-image: url(https://i.postimg.cc/SRbqMw3x/shapes.png); background-size: 100% 800%; background-position: 0 42.857%; background-repeat: no-repeat; }
#outer #footer { box-sizing: border-box; width: auto; margin: 190px 32px 60px 46px; padding: 30px 3.4vw 22px; background-color: var(--paper); background-image: linear-gradient(rgba(255, 255, 255, 0.55), rgba(255, 255, 255, 0.55)), url(https://i.postimg.cc/D03FXtH7/grain.png); background-size: 400px 400px; background-position: 0 0; background-repeat: repeat; border: 1px solid rgba(0, 0, 0, 0); border-image: url(https://i.postimg.cc/gJZmrYS0/crate.png) 288 232 152 208 round; border-image-width: 115px 93px 61px 83px; border-image-outset: 70px 42px 29px 53px; }
#outer #footer:after { content: ""; display: block; position: absolute; right: 9%; bottom: 100%; width: 216px; height: 137px; margin: 0 0 1px; visibility: visible; background-image: url(https://i.postimg.cc/5yW1CZT0/turn.png); background-size: 1200% 180px; background-position: 72.727% 0; background-repeat: no-repeat; }
#outer #footer li.module { font-size: 16px; }
#outer #footer a, #outer #footer button { font-size: 16px; }
#outer #footer .heading { font-size: 26px; }
#outer #header { max-width: 1200px; padding: 0 3.4vw 16px; }
#outer #greeting, #outer #header #login { margin: 0 0 20px; }
#outer #header:before { flex: 0 0 auto; width: 22vw; min-width: 172px; max-width: 290px; align-self: flex-start; aspect-ratio: 1.29; border: none; outline: none; box-shadow: none; background-color: rgba(0, 0, 0, 0); background-origin: border-box, border-box, border-box, border-box; background-clip: border-box, border-box, border-box, border-box; background-image: url(https://i.postimg.cc/xCznq0xj/box.png), url(https://i.postimg.cc/pTFRy2Gp/cat.gif), linear-gradient(rgba(255, 255, 255, 0.55), rgba(255, 255, 255, 0.55)), url(https://i.postimg.cc/D03FXtH7/grain.png); background-size: 100% 100%, 84% auto, 400px 400px, 400px 400px; background-position: 0 0, 59.7% 104.7%, 0 0, 0 0; background-repeat: no-repeat, no-repeat, repeat, repeat; background-blend-mode: darken, darken, normal, normal; }
#outer #header h1.heading { flex: 0 0 auto; width: 22vw; min-width: 122px; max-width: 290px; margin-right: -5px; }
#outer #header h1.heading a { min-height: 0; padding: 5.5% 9% 7% 10%; border: 1px solid rgba(0, 0, 0, 0); border-image: url(https://i.postimg.cc/cHn06s96/flap.png) 140 stretch; border-image-width: 52px 0px 52px 52px; border-image-outset: 8px 0px 22px 22px; background-color: var(--paper); background-image: url(https://i.postimg.cc/Xq63CTmV/name.png), linear-gradient(rgba(255, 255, 255, 0.55), rgba(255, 255, 255, 0.55)), url(https://i.postimg.cc/D03FXtH7/grain.png); background-size: contain, 400px 400px, 400px 400px; background-position: 50% 50%, 0 0, 0 0; background-repeat: no-repeat, repeat, repeat; background-origin: content-box, border-box, border-box; }
#outer #header > nav:last-of-type { flex: 0 0 auto; width: 22vw; min-width: 270px; max-width: 290px; margin: 0 0 0 -5px; }
#outer #header .primary { padding: 10px 18px 10px 26px; background-color: var(--paper); background-image: linear-gradient(rgba(255, 255, 255, 0.55), rgba(255, 255, 255, 0.55)), url(https://i.postimg.cc/D03FXtH7/grain.png); background-size: 400px 400px; background-position: 0 0; background-repeat: repeat; border: 1px solid rgba(0, 0, 0, 0); border-image: url(https://i.postimg.cc/cHn06s96/flap.png) 140 stretch; border-image-width: 52px 52px 52px 52px; border-image-outset: 8px 8px 22px 22px; }
#outer #header:after { flex: 0 0 auto; width: 22vw; min-width: 195px; max-width: 290px; margin: -5px 123px 0; padding: 10px 0 9px; background-color: var(--paper); background-image: linear-gradient(rgba(255, 255, 255, 0.55), rgba(255, 255, 255, 0.55)), url(https://i.postimg.cc/D03FXtH7/grain.png); background-size: 400px 400px; background-position: 0 0; background-repeat: repeat; border: 1px solid rgba(0, 0, 0, 0); border-image: url(https://i.postimg.cc/cHn06s96/flap.png) 140 stretch; border-image-width: 52px 52px 52px 52px; border-image-outset: 8px 8px 22px 22px; font-family: "Palatino Linotype", Palatino, "Book Antiqua", "URW Palladio L", serif; font-size: 1.1em; font-style: italic; font-weight: 400; }
#outer #header .clear { width: 270px; min-width: 0; margin: 0 0 0 -22vw; }
#outer #header .primary > li > a { color: var(--ink); font-family: "Palatino Linotype", Palatino, "Book Antiqua", "URW Palladio L", serif; font-weight: 400; letter-spacing: 0; text-transform: none; background-image: none; -webkit-background-clip: border-box; background-clip: border-box; -webkit-text-fill-color: var(--ink); }
#outer #header .primary > li > a:hover, #outer #header .primary > li > a:focus, #outer #header .primary > li.dropdown:hover > a, #outer #header .primary > li.open > a { -webkit-text-fill-color: var(--ink); background-image: url(https://i.postimg.cc/SRbqMw3x/shapes.png); background-size: 100% 800%; background-position: 0 85.714%; background-repeat: no-repeat; }
#outer #header .menu { border: 2px solid var(--ink); border-radius: 12px 22px 16px 28px; }
#outer #header .menu li a, #outer #header .primary .menu a, #outer #greeting .menu a { font-family: "Palatino Linotype", Palatino, "Book Antiqua", "URW Palladio L", serif; font-size: 16px; font-weight: 400; }
#outer #greeting .user > li > a { font-family: "Palatino Linotype", Palatino, "Book Antiqua", "URW Palladio L", serif; font-size: 16px; font-weight: 400; }
#outer #header #search p { border: none; background: none; background-image: url(https://i.postimg.cc/NMHBLgJK/line.png); background-size: 100% 12px; background-position: left bottom; background-repeat: no-repeat; }
#outer #header #search .text { font-family: "Palatino Linotype", Palatino, "Book Antiqua", "URW Palladio L", serif; font-weight: 400; }
#outer #header #search .button { background: none; color: var(--ink); font-family: "Palatino Linotype", Palatino, "Book Antiqua", "URW Palladio L", serif; font-style: italic; font-weight: 400; }
#outer #header #search .button:hover { background: none; text-decoration: underline; }
#outer #header .primary > li > a { padding: 5px 10px 6px 4px; font-size: 1.35em; }
#outer #header .primary > li.search { margin: 2px 0 0; }
#outer #header #search .text { height: 32px; font-size: 16px; }
#outer #header #search .button { height: 32px; font-size: 16px; }
#outer #main .splash > .module { flex: 1 1 330px; order: 4; }
#outer #main .splash > .intro { order: 0; flex: 1 1 100%; }
#outer #main .splash > .favorite, #outer #main .splash > .browse { order: 1; }
#outer #main .splash:not(:has(> .messages)) > .favorite, #outer #main .splash:not(:has(> .messages)) > .browse { flex-basis: 100%; }
#outer #main .splash > .messages { order: 2; }
#outer #main .splash > .readings { order: 3; flex: 1 1 100%; }
#outer #main .splash > .social { order: 5; padding-left: 14px; }
#outer #main .splash .news ul.news { margin: 12px 6px 44px 30px; padding: 20px 26px 8px; background-color: var(--paper); background-image: linear-gradient(rgba(255, 255, 255, 0.55), rgba(255, 255, 255, 0.55)), url(https://i.postimg.cc/D03FXtH7/grain.png); background-size: 400px 400px; background-position: 0 0; background-repeat: repeat; border: 1px solid rgba(0, 0, 0, 0); border-image: url(https://i.postimg.cc/26Zr3zcy/frame.png) 184 round; border-image-width: 79px; border-image-outset: 9px 9px 31px 31px; }
#outer #main .splash .news li.post { position: relative; margin: 0; padding: 4px 0 24px; background: none; background-image: url(https://i.postimg.cc/NMHBLgJK/line.png); background-size: 100% 12px; background-position: left bottom; background-repeat: no-repeat; }
#outer #main .splash .news li.post:last-child { background-image: none; padding-bottom: 12px; }
#outer #main .splash .news li.post + li.post { padding-top: 14px; }
#outer #main .splash .news h4.heading { font-size: 21px; line-height: 1.25; }
#outer #main .splash .news li.post:first-child h4.heading { font-size: 28px; line-height: 1.2; }
#outer #main .splash .news h4.heading a { display: inline-block; padding: 0; }
#outer #main .splash .news li.post:first-child h4.heading a { margin: 0 0 0 -18px; padding: 9px 40px 11px 18px; background-image: url(https://i.postimg.cc/SRbqMw3x/shapes.png); background-size: 100% 800%; background-position: 0 85.714%; background-repeat: no-repeat; }
#outer #main .splash .news h4.heading a:hover, #outer #main .splash .news h4.heading a:focus { text-decoration: underline; text-decoration-thickness: 1px; text-underline-offset: 5px; }
#outer #main .splash .news p.meta { margin: 3px 0 8px; color: var(--faded); font-size: 14.5px; font-style: italic; line-height: 1.45; }
#outer #main .splash .news blockquote { font-size: 17px; line-height: 1.55; }
#outer #main .splash .news p.jump { margin: 8px 0 0; }
#outer #main .splash .news p.jump a { font-size: 17px; font-style: italic; text-decoration: none; }
#outer #main .splash .news p.jump a:after { content: ""; display: inline-block; width: 20px; height: 20px; margin: 0 0 0 4px; vertical-align: -4px; background-image: url(https://i.postimg.cc/5yW1CZTN/marks.png); background-size: 160px 80px; background-position: -120px -60px; background-repeat: no-repeat; transition: transform 0.2s ease; }
#outer #main .splash .news p.jump a:hover:after { transform: translateX(5px); }
#outer #main .splash .news p.jump a:hover { text-decoration: underline; text-underline-offset: 4px; }
#outer #main .splash .social p.note { max-width: 36em; font-size: 17px; line-height: 1.55; }
#outer #main .splash .social ul { display: flex; flex-wrap: wrap; column-gap: 2px; margin: 14px -10px 20px -10px; }
#outer #main .splash .social li { flex: 0 0 auto; margin: 0; padding: 0; }
#outer #main .splash .social li a { display: block; width: 187px; margin: 0; padding: 0; background: none; color: var(--ink); font-size: 16px; font-style: italic; line-height: 1.3; text-align: center; text-decoration: none; }
#outer #main .splash .social li.tumblr a { width: 128px; }
#outer #main .splash .social li a .resp-sharing-button { display: block; margin: 0; padding: 0; border: none; border-radius: 0; background: none; box-shadow: none; color: var(--ink); font-family: "Palatino Linotype", Palatino, "Book Antiqua", "URW Palladio L", serif; font-size: 16px; text-align: center; }
#outer #main .splash .social li a .resp-sharing-button__icon { box-sizing: border-box; display: block; width: 128px; height: 128px; margin: 0 auto 4px; padding: 32px 30px 44px 46px; background-image: url(https://i.postimg.cc/zvY5g96z/rounds.png); background-size: 100% 400%; background-position: 0 33.333%; background-repeat: no-repeat; }
#outer #main .splash .social li a .resp-sharing-button__icon svg { display: block; width: 52px; height: 52px; margin: 0; fill: var(--ink); stroke: none; transition: transform 0.2s ease; }
#outer #main .splash .social li a:hover .resp-sharing-button__icon, #outer #main .splash .social li a:focus .resp-sharing-button__icon { background-image: url(https://i.postimg.cc/zvY5g96z/rounds.png); background-size: 100% 400%; background-position: 0 100%; background-repeat: no-repeat; }
#outer #main .splash .social li a:hover .resp-sharing-button__icon svg { transform: rotate(-8deg); }
#outer #main .splash .social li a:hover .resp-sharing-button { text-decoration: underline; text-decoration-thickness: 1px; text-underline-offset: 4px; }
#outer #main .splash .social:after { content: ""; display: block; visibility: visible; height: auto; width: 100%; max-width: 500px; aspect-ratio: 1.6; margin: 0; background-image: url(https://i.postimg.cc/5yW1CZT0/turn.png), url(https://i.postimg.cc/5yW1CZT0/turn.png), url(https://i.postimg.cc/5yW1CZT0/turn.png); background-size: 300% 33.333%; background-position: 0 0, 50% 50%, 100% 100%; background-repeat: no-repeat; }
#outer #main li.blurb > ul.tags { order: 1; margin: 0 0 10px; }
#outer #main li.blurb:has(> .header .required-tags):not(:where(.readings *)):not(:where(#chapters .userstuff *)) { display: grid; grid-template-columns: auto 1fr; align-content: start; padding-left: 0; }
#outer #main li.blurb:has(> .header .required-tags):not(:where(.readings *)):not(:where(#chapters .userstuff *)) > * { grid-column: 2; }
#outer #main li.blurb:has(> .header .required-tags):not(:where(.readings *)):not(:where(#chapters .userstuff *)):before { content: "."; order: 0; display: block; grid-column: 1; height: 0; overflow: hidden; font-size: 4px; letter-spacing: 76px; visibility: hidden; }
#outer #main li.blurb:has(> .header .required-tags):not(:where(.readings *)):not(:where(#chapters .userstuff *)) > ul.tags:after, #outer #main li.blurb:has(> .header .required-tags):not(:where(.readings *)):not(:where(#chapters .userstuff *)) > dl.stats:after, #outer #main li.blurb:has(> .header .required-tags):not(:where(.readings *)):not(:where(#chapters .userstuff *)) > blockquote.userstuff:after { content: ""; display: block; width: 0; height: 0; margin: 0 18411px 0 -4000vw; }
#outer #main li.blurb:has(> .header .required-tags):not(:where(.readings *)):not(:where(#chapters .userstuff *)) > .header.module:before { content: ""; position: relative; left: -4000vw; display: block; min-width: 0; max-width: 66px; aspect-ratio: 1; margin: 0 -17655px 0 4000vw; }
#outer #main li.blurb:has(> .header .required-tags):not(:where(.readings *)):not(:where(#chapters .userstuff *)) .required-tags .rating:before, #outer #main li.blurb:has(> .header .required-tags):not(:where(.readings *)):not(:where(#chapters .userstuff *)) .required-tags .warnings:before, #outer #main li.blurb:has(> .header .required-tags):not(:where(.readings *)):not(:where(#chapters .userstuff *)) .required-tags .category:before, #outer #main li.blurb:has(> .header .required-tags):not(:where(.readings *)):not(:where(#chapters .userstuff *)) ul.required-tags li:has(.iswip):before, #outer #main li.blurb:has(> .header .required-tags):not(:where(.readings *)):not(:where(#chapters .userstuff *)) ul.required-tags li:has(.external-work):before { left: -6px; right: -4000vw; width: auto; min-width: 0; max-width: 54px; margin: 0 18417px 0 0; }
#outer #main li.blurb:has(> .header .required-tags):not(:where(.readings *)):not(:where(#chapters .userstuff *)) .required-tags .rating:after, #outer #main li.blurb:has(> .header .required-tags):not(:where(.readings *)):not(:where(#chapters .userstuff *)) .required-tags .warnings:after, #outer #main li.blurb:has(> .header .required-tags):not(:where(.readings *)):not(:where(#chapters .userstuff *)) .required-tags .category:after, #outer #main li.blurb:has(> .header .required-tags):not(:where(.readings *)):not(:where(#chapters .userstuff *)) ul.required-tags li:has(.iswip):after, #outer #main li.blurb:has(> .header .required-tags):not(:where(.readings *)):not(:where(#chapters .userstuff *)) ul.required-tags li:has(.external-work):after { position: absolute; left: 0; right: -17643px; top: 0; bottom: auto; width: auto; min-width: 0; max-width: 54px; margin: 0 4000vw 0 0; visibility: visible; transform: none; }
#outer #main li.blurb:has(> .header .required-tags):not(:where(.readings *)):not(:where(#chapters .userstuff *)) .required-tags .warnings:after { left: 60px; right: -17703px; }
#outer #main li.blurb:has(> .header .required-tags):not(:where(.readings *)):not(:where(#chapters .userstuff *)) .required-tags .category:after { left: 120px; right: -17763px; }
#outer #main li.blurb:has(> .header .required-tags):not(:where(.readings *)):not(:where(#chapters .userstuff *)) ul.required-tags li:has(.iswip):after, #outer #main li.blurb:has(> .header .required-tags):not(:where(.readings *)):not(:where(#chapters .userstuff *)) ul.required-tags li:has(.external-work):after { left: 180px; right: -17823px; }
#outer #main li.blurb .required-tags .rating:after, #outer #main li.blurb .required-tags .warnings:after, #outer #main li.blurb .required-tags .category:after, #outer #main li.blurb ul.required-tags li:has(.iswip):after, #outer #main li.blurb ul.required-tags li:has(.external-work):after { content: ""; box-sizing: border-box; width: 54px; height: 54px; border: none; background-color: rgba(0, 0, 0, 0); background-image: url(https://i.postimg.cc/5yW1CZTN/marks.png); background-size: 432px 216px; background-repeat: no-repeat; }
#outer #main li.blurb .required-tags .rating-general-audience:after { background-position: 0px 0px; }
#outer #main li.blurb .required-tags .rating-teen:after { background-position: -54px 0px; }
#outer #main li.blurb .required-tags .rating-mature:after { background-position: -108px 0px; }
#outer #main li.blurb .required-tags .rating-explicit:after { background-position: -162px 0px; }
#outer #main li.blurb .required-tags .rating-notrated:after { background-position: -216px 0px; }
#outer #main li.blurb .required-tags .warning-no:after { background-position: -270px 0px; }
#outer #main li.blurb .required-tags .warning-choosenotto:after { background-position: -324px 0px; }
#outer #main li.blurb .required-tags .warning-yes:after { background-position: -378px 0px; }
#outer #main li.blurb .required-tags .category-femslash:after { background-position: 0px -54px; }
#outer #main li.blurb .required-tags .category-het:after { background-position: -54px -54px; }
#outer #main li.blurb .required-tags .category-gen:after { background-position: -108px -54px; }
#outer #main li.blurb .required-tags .category-slash:after { background-position: -162px -54px; }
#outer #main li.blurb .required-tags .category-multi:after { background-position: -216px -54px; }
#outer #main li.blurb .required-tags .category-other:after { background-position: -270px -54px; }
#outer #main li.blurb .required-tags .category-none:after { background-position: -324px -54px; }
#outer #main li.blurb ul.required-tags li:has(.complete-yes):after { background-position: -378px -54px; }
#outer #main li.blurb ul.required-tags li:has(.complete-no):after { background-position: 0px -108px; }
#outer #main li.blurb ul.required-tags li:has(.external-work):after { background-position: -54px -108px; }
#outer #main li.bookmark.blurb .user.module { margin-left: -10px; padding-left: 28px; }
#outer #main li.blurb:has(> .header .required-tags):not(:where(.readings *)):not(:where(#chapters .userstuff *)) > * { max-width: 90.8vw; }
#outer #main li.blurb:has(> .header .required-tags):not(:where(.readings *)):not(:where(#chapters .userstuff *)) > .header.module { overflow: hidden; padding-right: 0; }
#outer #main li.blurb:has(> .header .required-tags):not(:where(.readings *)):not(:where(#chapters .userstuff *)):has(p.status .rec) > .header h4.heading, #outer #main li.blurb:has(> .header .required-tags):not(:where(.readings *)):not(:where(#chapters .userstuff *)):has(p.status .private) > .header h4.heading { padding-right: 64px; }