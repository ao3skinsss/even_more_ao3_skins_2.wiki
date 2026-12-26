```css

body,
body.javascript {
  --bg: #f23f1e;
  --in: #1c0a07;
  --fr: #fae0b0;
  margin: 0;
  background: #1c0a07;
  color: #1c0a07;
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif;
  font-size: 100%;
  line-height: 1.45;
}
#outer {
  position: relative;
  z-index: 0;
  overflow: hidden;
  background: var(--bg);
}
#outer.filtering {
  right: auto;
}
h1,
h2,
h3,
h4,
h5,
h6,
.heading {
  font-family: Impact,Haettenschweiler,"DIN Condensed","Arial Narrow Bold",Anton,"Avenir Next Condensed","Roboto Condensed","sans-serif-condensed","Liberation Sans Narrow",sans-serif;
  font-weight: 700;
  font-synthesis: none;
  color: #1c0a07;
  line-height: 1.1;
}
a,
a:link,
a:visited,
a:visited:hover {
  color: #1c0a07;
  text-decoration: none;
  border-bottom: 2px solid #1c0a07;
}
a:hover {
  color: #fff4da;
  background: #1c0a07;
}
a:active,
a:focus,
button:focus {
  outline: 0;
}
a:focus-visible,
button:focus-visible,
input:focus-visible,
select:focus-visible,
textarea:focus-visible,
[tabindex]:focus-visible {
  outline: 2.25px solid #1c0a07;
  outline-offset: 2.25px;
}
blockquote,
address,
.datetime {
  font-family: inherit;
}
.dropdown,
.secondary,
.toggled form,
.dynamic form {
  background: none;
  color: #1c0a07;
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif;
  line-height: inherit;
}
hr {
  border: 0;
  height: 3px;
  margin: 1.6em 0;
  background: #1c0a07;
}
kbd,
tt,
code,
var,
pre,
samp {
  font-size: .92em;
}
kbd,
code {
  padding: .1em .35em;
  background: #fff6e259;
  box-shadow: 0 0 0 1px #1c0a0738;
  color: inherit;
}
kbd {
  white-space: nowrap;
}
abbr,
dfn {
  cursor: help;
}
::selection {
  background: #1c0a07;
  color: #fff4da;
}
.landmark a {
  border: 0;
}
#header {
  position: relative;
  z-index: 5;
  width: 92.5%;
  max-width: 930px;
  margin: 0 auto;
  padding: 0;
  font-size: 1em;
}
#header .clear {
  display: none;
}
#header h1.heading {
  position: relative;
  float: none;
  height: 45.07vw;
  max-height: 317.5px;
  margin: 0;
  padding: 76.5px 0 0;
}
#header h1.heading a {
  display: flex;
  flex-wrap: wrap-reverse;
  align-content: flex-start;
  align-items: flex-start;
  height: 100%;
  overflow: hidden;
  border: 0;
  background: none;
  color: #1c0a07;
  font-family: Impact,Haettenschweiler,"DIN Condensed","Arial Narrow Bold",Anton,"Avenir Next Condensed","Roboto Condensed","sans-serif-condensed","Liberation Sans Narrow",sans-serif;
  font-weight: 700;
  font-synthesis: none;
  font-size: 1em;
  letter-spacing: -.01em;
  text-transform: uppercase;
}
#header h1.heading a:before {
  content: "";
  position: absolute;
  z-index: 3;
  left: 0;
  right: 0;
  top: 0;
  bottom: 0;
}
#header h1.heading a span,
#header h1.heading a:after {
  position: relative;
  z-index: 2;
  display: flex;
  align-items: flex-end;
  box-sizing: border-box;
  height: 100%;
  padding-bottom: .08em;
  line-height: .96;
}
#header h1.heading a span {
  flex: 1 1 0;
  min-width: 0;
  overflow: hidden;
  font-size: 18.1vw;
}
#header h1.heading a:after {
  content: "Archive of Our Own";
  flex: 9999 0 561px;
  padding-right: 82.5px;
  font-size: 106.5px;
}
#header h1.heading .logo {
  display: none;
}
#header #greeting,
#header #login {
  position: absolute;
  z-index: 4;
  right: 0;
  top: 1.5em;
  float: none;
  margin: 0;
}
#header #greeting {
  display: flex;
  align-items: center;
}
#header #greeting .user,
#header #login .user {
  display: flex;
  flex-wrap: wrap;
  justify-content: flex-end;
  position: static;
  float: none;
  margin: 0;
  padding: 0;
}
#header #greeting .user>li {
  float: none;
  margin: 0 0 0 1em;
}
#header #greeting .user>li>a,
#header #login .user>a {
  display: inline-block;
  height: auto;
  padding: 0 .25em;
  border: 0;
  border-bottom: 2px solid #1c0a07;
  border-radius: 0;
  background: var(--bg);
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif;
  font-size: 1.04em;
  font-weight: 700;
  line-height: 1.3;
  color: #1c0a07;
}
#header #greeting .user>li>a:hover,
#header #greeting .user>li>a:focus,
#header #greeting .user>li.open>a,
#header #login .user>a:hover {
  background: #1c0a07;
  color: #fff4da;
}
#header #greeting p.icon {
  float: none;
  order: -1;
  width: auto;
  height: auto;
  margin: 0;
  padding: 0;
  line-height: 0;
}
#header #greeting p.icon a {
  display: block;
  padding: 0;
  border: 0;
  background: none;
}
#header #greeting img.icon {
  width: 2.1em;
  height: 2.1em;
  box-shadow: 0 0 0 2.25px #1c0a07;
}
#header nav:last-of-type {
  position: relative;
  z-index: 3;
  margin: 0 4.6% 0 0;
  background-color: #fae0b0;
}
#header nav:last-of-type:before {
  content: "";
  display: block;
  position: absolute;
  left: 0;
  right: 0;
  top: auto;
  bottom: 100%;
  width: auto;
  height: 4.6vw;
  max-height: 21px;
  background: #fff4da;
  transform: skewX(-45deg);
  transform-origin: 0 100%;
}
#header nav:last-of-type:after {
  content: "";
  display: block;
  position: absolute;
  top: 0;
  bottom: 0;
  left: 100%;
  right: auto;
  width: 4.6vw;
  max-width: 21px;
  height: auto;
  background: #cf8b45;
  transform: skewY(-45deg);
  transform-origin: 0 0;
  visibility: visible;
}
#header .primary {
  display: flex;
  flex-wrap: wrap;
  float: none;
  width: auto;
  margin: 0;
  padding: 0;
  background: none;
  box-shadow: none;
}
#header .primary>li,
#header .primary>li:first-of-type {
  flex: 0 1 auto;
  float: none;
  margin: 0;
}
#header .primary>li>a,
#header .primary .open>a,
#header .primary .dropdown:hover>a,
#header .primary .dropdown>a:focus {
  display: flex;
  align-items: center;
  height: 100%;
  box-sizing: border-box;
  min-height: 2.4em;
  margin: 0;
  padding: .3em .39em;
  border: 0;
  background: none;
  font-family: Impact,Haettenschweiler,"DIN Condensed","Arial Narrow Bold",Anton,"Avenir Next Condensed","Roboto Condensed","sans-serif-condensed","Liberation Sans Narrow",sans-serif;
  font-weight: 700;
  font-synthesis: none;
  font-size: 1.31em;
  line-height: 1;
  color: #1c0a07;
}
#header .primary>li>a:hover,
#header .primary .open>a,
#header .primary .dropdown:hover>a {
  background: #1c0a07;
  color: #fff4da;
}
#header .primary>li.search {
  flex: 1 1 225px;
  box-sizing: border-box;
  min-width: 0;
  display: flex;
  align-items: center;
  margin: 0 0 0 auto;
  padding: .6em 1.5em .6em 1.6em;
  background: #1c0a07;
}
#header #search {
  flex: 1 1 auto;
  min-width: 0;
}
#header #search fieldset {
  display: block;
  margin: 0;
  padding: 0;
  font-size: 1em;
  background: none;
}
#header #search p {
  display: flex;
  align-items: center;
  margin: 0;
  padding: 0;
}
#header #search .landmark {
  position: absolute;
}
#header #search input.text {
  flex: 1 1 45px;
  min-width: 0;
  width: 45px;
  box-sizing: border-box;
  height: 2.6em;
  margin: 0;
  padding: 0;
  border: 0;
  border-bottom: 2px solid #fae0b0;
  border-radius: 0;
  background: none;
  box-shadow: none;
  color: #fff4da;
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif;
  font-size: 1.06em;
}
#header #search input.text:focus {
  outline: 0;
  border-bottom-color: #f23f1e;
  color: #fff4da;
  background: none;
}
#header #search .submit {
  flex: none;
  margin: 0 0 0 1em;
  padding: 0;
}
#header #search input.button {
  width: auto;
  height: auto;
  margin: 0;
  padding: .2em 0;
  border: 0;
  background: none;
  box-shadow: none;
  color: #fff4da;
  font-family: Impact,Haettenschweiler,"DIN Condensed","Arial Narrow Bold",Anton,"Avenir Next Condensed","Roboto Condensed","sans-serif-condensed","Liberation Sans Narrow",sans-serif;
  font-weight: 700;
  font-synthesis: none;
  font-size: 1.37em;
  transform: none;
  cursor: pointer;
}
#header #search input.button:hover {
  color: #ff8a66;
}
.search [role="tooltip"] {
  padding: .4em .7em;
  border: 0;
  background: #fff4da;
  color: #1c0a07;
  font-size: .82em;
  z-index: 9;
}
#header .menu {
  box-sizing: border-box;
  padding: .4em 0;
  border: 0;
  background: #1c0a07;
  box-shadow: none;
  filter: none;
  z-index: 60;
  text-align: left;
}
#header .menu li,
#header .menu li:last-child {
  margin: 0;
  border: 0;
}
#header .dropdown .menu li a,
#header .primary .menu a,
#header .open .menu li a {
  display: block;
  height: auto;
  padding: .5em 1.1em .55em;
  border: 0;
  background: none;
  box-shadow: none;
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif;
  font-size: 1em;
  font-weight: 700;
  line-height: 1.3;
  color: #fff4da;
  text-align: left;
  white-space: normal;
}
#header .dropdown .menu li a:hover,
#header .dropdown .menu li a:focus {
  background: #f23f1e;
  color: #1c0a07;
}
#header h2.collections {
  position: relative;
  z-index: 3;
  margin: 1.3em 0 0;
  padding: 0;
  border: 0;
  font-family: Impact,Haettenschweiler,"DIN Condensed","Arial Narrow Bold",Anton,"Avenir Next Condensed","Roboto Condensed","sans-serif-condensed","Liberation Sans Narrow",sans-serif;
  font-weight: 700;
  font-synthesis: none;
  font-size: 1.74em;
  color: #fff4da;
}
#small_login {
  right: 0;
  top: 100%;
  box-sizing: border-box;
  width: 20em;
  max-width: 92vw;
  margin: .5em 0 0;
  padding: 1.1em 1.3em;
  border: 0;
  background: #1c0a07;
  box-shadow: none;
  color: #fff4da;
  z-index: 70;
  text-align: left;
}
#header #small_login {
  margin-left: 0;
}
#small_login form {
  margin: 0;
}
#small_login dl {
  background: none;
  border: 0;
}
#small_login dt,
#small_login dd {
  float: none;
  width: auto;
  padding: .25em 0;
  border: 0;
}
#small_login dt label,
#small_login label {
  color: #fff4da;
}
#small_login .submit {
  padding: .5em 0;
}
#header #small_login .submit input[type="submit"] {
  padding: .3em .8em .38em;
  background: #f23f1e;
  color: #1c0a07;
}
#small_login label.action {
  background: none;
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif;
  font-size: 1em;
  font-weight: 700;
  color: #fff4da;
}
#small_login .footnote {
  float: none;
  margin: 0;
  padding: .3em 0 0;
}
#small_login .footnote a,
#header #small_login .footnote a {
  background: none;
  color: #fff4da;
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif;
  font-size: .95em;
  font-weight: 700;
  border-bottom: 2px solid #fff4da;
  padding: 0;
}
#inner {
  position: relative;
  z-index: 1;
  float: none;
  display: flex;
  flex-wrap: wrap;
  align-items: flex-start;
  justify-content: center;
  column-gap: 4%;
  width: 92.5%;
  max-width: 888px;
  margin: 0 auto;
  padding: 1.6em 0 102px;
}
#main,
#main.dashboard,
#main.errors,
#main.session {
  flex: 999 1 420px;
  position: relative;
  box-sizing: border-box;
  min-width: 0;
  max-width: 720px;
  width: auto;
  float: none;
  min-height: 270px;
  margin: 0;
  padding: 0 0 1em;
  font-size: 1em;
  line-height: 1.5;
  background: none;
}
#main.filtered,
#main.dashboard {
  max-width: 888px;
}
#main>.clear,
#main .clear {
  display: none;
}
#main>form {
  float: none;
  width: auto;
}
#main>div.flash:empty {
  display: none;
}
#main .module,
#main .index,
#main .index .index {
  float: none;
  width: auto;
}
#main p {
  margin-top: .8em;
  margin-bottom: .8em;
}
#main h2.heading {
  display: block;
  margin: .62em 0 .34em;
  padding: 0;
  border: 0;
  background: none;
  font-family: Impact,Haettenschweiler,"DIN Condensed","Arial Narrow Bold",Anton,"Avenir Next Condensed","Roboto Condensed","sans-serif-condensed","Liberation Sans Narrow",sans-serif;
  font-weight: 700;
  font-synthesis: none;
  font-size: 13.4vmin;
  line-height: 1;
  letter-spacing: -.005em;
  text-transform: uppercase;
  color: #fff4da;
  text-wrap: balance;
  overflow-wrap: break-word;
}
#main h2.heading a,
#main h2.heading a.tag {
  color: #1c0a07;
  border: 0;
  background: none;
}
#main h2.heading a:hover {
  color: #1c0a07;
  border-bottom: 3px solid;
}
#main>h2.heading:has(>a.tag:last-child) {
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif;
  font-size: 1.2em;
  font-weight: 700;
  line-height: 1.3;
  letter-spacing: 0;
  text-transform: none;
  color: #1c0a07;
  margin: 1.2em 0 1em;
}
#main>h2.heading>a.tag:last-child {
  display: block;
  margin-top: .02em;
  font-family: Impact,Haettenschweiler,"DIN Condensed","Arial Narrow Bold",Anton,"Avenir Next Condensed","Roboto Condensed","sans-serif-condensed","Liberation Sans Narrow",sans-serif;
  font-weight: 700;
  font-synthesis: none;
  font-size: 14.6vmin;
  line-height: 1;
  text-transform: uppercase;
  color: #fff4da;
}
#main h3.heading {
  display: block;
  margin: 1.3em 0 .4em;
  font-family: Impact,Haettenschweiler,"DIN Condensed","Arial Narrow Bold",Anton,"Avenir Next Condensed","Roboto Condensed","sans-serif-condensed","Liberation Sans Narrow",sans-serif;
  font-weight: 700;
  font-synthesis: none;
  font-size: 1.96em;
  line-height: 1.05;
  text-transform: uppercase;
  color: #fff4da;
}
#main h4.heading {
  margin: 1em 0 .35em;
  font-size: 1.41em;
  line-height: 1.1;
}
#main h2.landmark,
#main h3.landmark,
#main h4.landmark,
#main h5.landmark,
#main h6.landmark {
  display: block;
  margin: 0;
  padding: 0;
  border: 0;
  font-size: 0;
  line-height: 0;
}
#main .heading .byline,
#main .heading strong,
#main .heading b {
  font-weight: inherit;
}
#main>.navigation>ul.actions,
#main>ul.actions,
#main>ol.actions,
#main ol.pagination,
#main div.work:not(.listbox)>ul.actions,
#main .listbox>ul.actions,
#feedback>ul.actions,
#main .header>ul.actions,
#main>.actions>ul.actions,
#main>.home>ul.actions {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  column-gap: 1.7em;
  float: none;
  clear: both;
  margin: 1.1em 0 1.6em;
  padding: 0;
  text-align: left;
}
#main>.navigation {
  padding: 0;
}
#main>.navigation>ul.actions>li,
#main>ul.actions>li,
#main>ol.actions>li,
#main ol.pagination>li,
#main div.work:not(.listbox)>ul.actions>li,
#main .listbox>ul.actions>li,
#feedback>ul.actions>li,
#main .header>ul.actions>li,
#main>.actions>ul.actions>li,
#main>.home>ul.actions>li {
  flex: 0 1 auto;
  max-width: 100%;
  margin: .3em 0;
  padding: 0;
}
#main>.navigation>ul.actions>li>a,
#main>ul.actions>li>a,
#main>ol.actions>li>a,
#main ol.pagination>li>a,
#main div.work:not(.listbox)>ul.actions>li>a,
#main .listbox>ul.actions>li>a,
#feedback>ul.actions>li>a,
#main .header>ul.actions>li>a,
#main>.actions>ul.actions>li>a,
#main>.home>ul.actions>li>a,
#main>.navigation>ul.actions>li>button,
#main>ul.actions>li>button,
#main>ol.actions>li>button,
#main ol.pagination>li>button,
#main div.work:not(.listbox)>ul.actions>li>button,
#main .listbox>ul.actions>li>button,
#feedback>ul.actions>li>button,
#main .header>ul.actions>li>button,
#main>.actions>ul.actions>li>button,
#main>.home>ul.actions>li>button,
#main>.navigation>ul.actions>li>form>button,
#main>ul.actions>li>form>button,
#main>ol.actions>li>form>button,
#main ol.pagination>li>form>button,
#main div.work:not(.listbox)>ul.actions>li>form>button,
#main .listbox>ul.actions>li>form>button,
#feedback>ul.actions>li>form>button,
#main .header>ul.actions>li>form>button,
#main>.actions>ul.actions>li>form>button,
#main>.home>ul.actions>li>form>button,
#main>.navigation>ul.actions>li>form>input,
#main>ul.actions>li>form>input,
#main>ol.actions>li>form>input,
#main ol.pagination>li>form>input,
#main div.work:not(.listbox)>ul.actions>li>form>input,
#main .listbox>ul.actions>li>form>input,
#feedback>ul.actions>li>form>input,
#main .header>ul.actions>li>form>input,
#main>.actions>ul.actions>li>form>input,
#main>.home>ul.actions>li>form>input {
  display: inline-block;
  width: auto;
  height: auto;
  margin: 0;
  padding: 0 0 .06em;
  border: 0;
  border-bottom: 3px solid #1c0a07;
  border-radius: 0;
  background: none;
  box-shadow: none;
  transform: none;
  font-family: Impact,Haettenschweiler,"DIN Condensed","Arial Narrow Bold",Anton,"Avenir Next Condensed","Roboto Condensed","sans-serif-condensed","Liberation Sans Narrow",sans-serif;
  font-weight: 700;
  font-synthesis: none;
  font-size: 1.44em;
  line-height: 1.15;
  color: #1c0a07;
  white-space: normal;
  cursor: pointer;
}
#main>.navigation>ul.actions>li>a:hover,
#main>ul.actions>li>a:hover,
#main>ol.actions>li>a:hover,
#main ol.pagination>li>a:hover,
#main div.work:not(.listbox)>ul.actions>li>a:hover,
#main .listbox>ul.actions>li>a:hover,
#feedback>ul.actions>li>a:hover,
#main .header>ul.actions>li>a:hover,
#main>.actions>ul.actions>li>a:hover,
#main>.home>ul.actions>li>a:hover,
#main>.navigation>ul.actions>li>button:hover,
#main>ul.actions>li>button:hover,
#main>ol.actions>li>button:hover,
#main ol.pagination>li>button:hover,
#main div.work:not(.listbox)>ul.actions>li>button:hover,
#main .listbox>ul.actions>li>button:hover,
#feedback>ul.actions>li>button:hover,
#main .header>ul.actions>li>button:hover,
#main>.actions>ul.actions>li>button:hover,
#main>.home>ul.actions>li>button:hover,
#main>.navigation>ul.actions>li>form>button:hover,
#main>ul.actions>li>form>button:hover,
#main>ol.actions>li>form>button:hover,
#main ol.pagination>li>form>button:hover,
#main div.work:not(.listbox)>ul.actions>li>form>button:hover,
#main .listbox>ul.actions>li>form>button:hover,
#feedback>ul.actions>li>form>button:hover,
#main .header>ul.actions>li>form>button:hover,
#main>.actions>ul.actions>li>form>button:hover,
#main>.home>ul.actions>li>form>button:hover,
#main>.navigation>ul.actions>li>form>input:hover,
#main>ul.actions>li>form>input:hover,
#main>ol.actions>li>form>input:hover,
#main ol.pagination>li>form>input:hover,
#main div.work:not(.listbox)>ul.actions>li>form>input:hover,
#main .listbox>ul.actions>li>form>input:hover,
#feedback>ul.actions>li>form>input:hover,
#main .header>ul.actions>li>form>input:hover,
#main>.actions>ul.actions>li>form>input:hover,
#main>.home>ul.actions>li>form>input:hover {
  color: #fff4da;
  border-bottom-color: #fff4da;
  background: none;
  box-shadow: none;
  transform: none;
}
#main>.navigation>ul.actions>li>.current,
#main>ul.actions>li>.current,
#main>ol.actions>li>.current,
#main ol.pagination>li>.current,
#main div.work:not(.listbox)>ul.actions>li>.current,
#main .listbox>ul.actions>li>.current,
#feedback>ul.actions>li>.current,
#main .header>ul.actions>li>.current,
#main>.actions>ul.actions>li>.current,
#main>.home>ul.actions>li>.current,
#main>.navigation>ul.actions>li>span.current,
#main>ul.actions>li>span.current,
#main>ol.actions>li>span.current,
#main ol.pagination>li>span.current,
#main div.work:not(.listbox)>ul.actions>li>span.current,
#main .listbox>ul.actions>li>span.current,
#feedback>ul.actions>li>span.current,
#main .header>ul.actions>li>span.current,
#main>.actions>ul.actions>li>span.current,
#main>.home>ul.actions>li>span.current,
#main>.navigation>ul.actions>li>a.current,
#main>ul.actions>li>a.current,
#main>ol.actions>li>a.current,
#main ol.pagination>li>a.current,
#main div.work:not(.listbox)>ul.actions>li>a.current,
#main .listbox>ul.actions>li>a.current,
#feedback>ul.actions>li>a.current,
#main .header>ul.actions>li>a.current,
#main>.actions>ul.actions>li>a.current,
#main>.home>ul.actions>li>a.current {
  display: inline-block;
  height: auto;
  margin: 0;
  padding: .22em .62em .28em;
  border: 0;
  border-radius: 0;
  background: #1c0a07;
  box-shadow: none;
  font-family: Impact,Haettenschweiler,"DIN Condensed","Arial Narrow Bold",Anton,"Avenir Next Condensed","Roboto Condensed","sans-serif-condensed","Liberation Sans Narrow",sans-serif;
  font-weight: 700;
  font-synthesis: none;
  font-size: 1.44em;
  line-height: 1.1;
  color: #fff4da;
}
#main>.navigation>ul.actions>li>h4.heading,
#main>ul.actions>li>h4.heading,
#main>ol.actions>li>h4.heading,
#main ol.pagination>li>h4.heading,
#main div.work:not(.listbox)>ul.actions>li>h4.heading,
#main .listbox>ul.actions>li>h4.heading,
#feedback>ul.actions>li>h4.heading,
#main .header>ul.actions>li>h4.heading,
#main>.actions>ul.actions>li>h4.heading,
#main>.home>ul.actions>li>h4.heading {
  margin: 0;
  font-size: 1.58em;
  color: #fff4da;
}
#main a.rss span {
  padding: 0;
  background: none;
}
#main ol.pagination {
  justify-content: center;
  column-gap: 1.3em;
  margin: 1.6em 0;
}
#main ol.pagination>li>a,
#main ol.pagination>li>span {
  border-bottom: 0;
  font-size: 1.59em;
}
#main ol.pagination>li>a:hover {
  color: #fff4da;
}
#main ol.pagination>li>.current {
  padding: .3em .85em .35em;
}
#main ol.pagination .disabled,
#main ol.pagination .gap {
  font-family: Impact,Haettenschweiler,"DIN Condensed","Arial Narrow Bold",Anton,"Avenir Next Condensed","Roboto Condensed","sans-serif-condensed","Liberation Sans Narrow",sans-serif;
  font-weight: 700;
  font-synthesis: none;
  font-size: 1.59em;
  color: #340600;
  background: none;
}
#main ol.pagination~ol.pagination {
  margin-top: 2.4em;
}
.actions a,
.actions a:link,
.action,
.action:link,
.actions button,
.actions input,
input[type="submit"],
button,
.actions label,
label.action {
  display: inline-block;
  box-sizing: border-box;
  width: auto;
  height: auto;
  margin: .15em 0;
  padding: .34em .8em .42em;
  border: 0;
  border-radius: 0;
  background: #1c0a07;
  background-image: none;
  box-shadow: none;
  font-family: Impact,Haettenschweiler,"DIN Condensed","Arial Narrow Bold",Anton,"Avenir Next Condensed","Roboto Condensed","sans-serif-condensed","Liberation Sans Narrow",sans-serif;
  font-weight: 700;
  font-synthesis: none;
  font-size: 1.12em;
  line-height: 1.2;
  color: #fff4da;
  white-space: normal;
  text-decoration: none;
  cursor: pointer;
  transition: transform .15s ease;
}
.actions a:hover,
.actions button:hover,
.actions input:hover,
.actions a:focus,
.actions button:focus,
.actions input:focus,
label.action:hover,
.action:hover,
.action:focus,
input[type="submit"]:hover {
  border: 0;
  background: #a81f07;
  box-shadow: none;
  color: #fff;
}
.actions a:visited,
.action:visited,
.action a:link,
.action a:visited {
  color: #fff4da;
}
.actions a:active,
.current,
a.current,
a:link.current,
.current a:visited,
.actions span.current {
  border: 0;
  border-radius: 0;
  background: #1c0a07;
  background-image: none;
  box-shadow: none;
  color: #fff4da;
}
span.current {
  display: inline-block;
  box-sizing: border-box;
  height: auto;
  padding: .34em .8em .42em;
  font-family: Impact,Haettenschweiler,"DIN Condensed","Arial Narrow Bold",Anton,"Avenir Next Condensed","Roboto Condensed","sans-serif-condensed","Liberation Sans Narrow",sans-serif;
  font-weight: 700;
  font-synthesis: none;
  font-size: 1.12em;
  line-height: 1.2;
}
[disabled] {
  opacity: .6;
  cursor: default;
}
.actions label.disabled,
button[disabled],
input[type="submit"][disabled] {
  opacity: 1;
  background: #d9b98a;
  color: #5a3a2e;
  cursor: default;
}
.actions input[type="checkbox"],
.actions input[type="radio"] {
  width: auto;
  margin: 0 .45em 0 0;
  padding: 0;
  background: none;
}
.actions a.symbol,
.action a,
.symbol a,
a.symbol {
  padding: 0;
  border: 0;
  background: none;
}
.actions a.symbol:hover {
  background: none;
  transform: none;
}
.delete a,
span.delete {
  margin: 0 .1em 0 .45em;
  padding: 0 .4em .08em;
  border: 0;
  border-radius: 0;
  background: #a81f07;
  box-shadow: none;
  color: #fff;
  font-weight: 700;
}
span.delete a {
  margin: 0;
  padding: 0;
  background: none;
  color: #fff;
  border: 0;
}
ul.actions,
p.actions,
li.actions,
span.actions,
fieldset.actions,
dd.actions {
  padding: 0;
}
#main ol.index,
#main ul.index {
  margin: 0;
  padding: 0;
}
#main ol.index:has(>.blurb),
#main ul.index:has(>.blurb) {
  padding-top: 22.5px;
}
li.blurb,
.blurb .blurb {
  display: flow-root;
  position: relative;
  clear: both;
  box-sizing: border-box;
  margin: 0 4.6% 3.7em 0;
  padding: 1.9em 4.6% 1.2em;
  border: 0;
  border-radius: 0;
  overflow: visible;
  opacity: 1;
  background-color: #fae0b0;
  transition: transform .35s ease-out;
}
li.blurb:before {
  content: "";
  display: block;
  position: absolute;
  left: 0;
  right: 0;
  top: auto;
  bottom: 100%;
  width: auto;
  height: 4.6vw;
  max-height: 22.5px;
  background: #fff4da;
  transform: skewX(-45deg);
  transform-origin: 0 100%;
}
li.blurb:after {
  content: "";
  display: block;
  position: absolute;
  top: 0;
  bottom: 0;
  left: 100%;
  right: auto;
  width: 4.6vw;
  max-width: 22.5px;
  height: auto;
  background: linear-gradient(#8f4f2000 18%,#8f4f208c 18%,#8f4f208c 19%,#8f4f2000 19%,#8f4f2000 46%,#8f4f208c 46%,#8f4f208c 47%,#8f4f2000 47%,#8f4f2000 77%,#8f4f208c 77%,#8f4f208c 78%,#8f4f2000 78%),#cf8b45;
  transform: skewY(-45deg);
  transform-origin: 0 0;
  visibility: visible;
}
li.blurb:hover,
li.blurb:focus-within {
  transform: none;
}
#main li.blurb {
  display: flow-root;
}
#main li.blurb blockquote {
  text-align: left;
}
#outer #main li.blurb>blockquote {
  max-width: 100%;
}
#main li.blurb>.landmark,
#main li.blurb .landmark {
  position: absolute;
  clear: none;
}
#main li.blurb>.header,
#main li.blurb>.notice,
#main li.blurb>ul.tags,
#main li.blurb>blockquote,
#main li.blurb>ul.series,
#main li.blurb>p.type {
  float: left;
  clear: left;
  box-sizing: border-box;
  width: 355.5px;
  max-width: 100%;
  margin-right: 22.5px;
}
#main:not(.filtered) li.blurb>.header,
#main:not(.filtered) li.blurb>ul.tags,
#main:not(.filtered) li.blurb>blockquote,
#main:not(.filtered) li.blurb>ul.series,
#main:not(.filtered) li.blurb>p.type {
  width: 442.5px;
}
#main li.blurb .header {
  display: flex;
  flex-direction: column;
  position: static;
  min-height: 0;
  margin-top: 0;
  margin-bottom: 0;
  padding: 0;
  border: 0;
}
#main li.blurb .header h4.heading {
  margin: 0;
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif;
  font-size: 1.04em;
  font-weight: 700;
  line-height: 1.35;
  color: #1c0a07;
}
#main li.blurb .header h4.heading a {
  border: 0;
  color: #a81f07;
}
#main li.blurb .header h4.heading a:first-child {
  display: block;
  margin: 0 0 .16em;
  font-family: Impact,Haettenschweiler,"DIN Condensed","Arial Narrow Bold",Anton,"Avenir Next Condensed","Roboto Condensed","sans-serif-condensed","Liberation Sans Narrow",sans-serif;
  font-weight: 700;
  font-synthesis: none;
  font-size: 2.26em;
  line-height: 1.02;
  text-transform: uppercase;
  color: #1c0a07;
  text-wrap: balance;
  overflow-wrap: break-word;
}
#main li.blurb .header h4.heading a:hover {
  background: none;
  color: #a81f07;
}
#main li.blurb .header h5.heading {
  margin: .15em 0 0;
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif;
  font-size: 1em;
  font-weight: 400;
  line-height: 1.4;
}
#main li.blurb .header h5.heading a {
  border: 0;
  color: #1c0a07;
}
#main li.blurb .header h5.heading a:hover {
  background: #1c0a07;
  color: #fff4da;
}
#main li.blurb p.datetime {
  position: static;
  order: 6;
  margin: .55em 0 0;
  font-size: .92em;
}
#main ul.required-tags {
  display: flex;
  flex-wrap: wrap;
  position: static;
  width: auto;
  margin: .75em 0 0;
  padding: 0;
}
#main ul.required-tags li,
#main ul.required-tags li a,
#main ul.required-tags li span {
  display: block;
  position: static;
  width: auto;
  height: auto;
  margin: 0;
  padding: 0;
  border: 0;
  background: none;
}
#main ul.required-tags li {
  margin: 0 .5em .4em 0;
}
#main ul.required-tags li>a>span {
  padding: .22em .7em .3em;
  box-shadow: inset 0 0 0 2px #1c0a07;
  color: #1c0a07;
  font-size: .9em;
  font-weight: 700;
  line-height: 1.35;
}
#main ul.required-tags li>a:hover>span {
  background: #1c0a07;
  color: #fff4da;
}
#main ul.required-tags span.text {
  width: auto;
  height: auto;
  font-size: 1em;
  color: inherit;
}
#main ul.required-tags .rating .text,
#main ul.required-tags .warnings .text {
  display: none;
}
#main ul.required-tags li>a>span.rating {
  background: #1c0a07;
  color: #fff4da;
}
#main ul.required-tags li>a>span.rating-explicit,
#main ul.required-tags li>a>span.warning-yes {
  background: #a81f07;
  box-shadow: none;
  color: #fff;
}
.required-tags .rating-general-audience:after {
  content: "General";
}
.required-tags .rating-teen:after {
  content: "Teen";
}
.required-tags .rating-mature:after {
  content: "Mature";
}
.required-tags .rating-explicit:after {
  content: "Explicit";
}
.required-tags .rating-notrated:after {
  content: "Not rated";
}
.required-tags .warning-no:after {
  content: "No warnings";
}
.required-tags .warning-choosenotto:after {
  content: "Chose not to warn";
}
.required-tags .warning-yes:after {
  content: "Has warnings";
}
#main ul.tags li,
#main .meta ul.tags li {
  font-size: .95em;
  line-height: 1.6;
}
#main li.blurb>ul.tags {
  margin-top: .75em;
  margin-bottom: 0;
  padding: 0;
}
a.tag,
a.tag:link,
a.tag:visited {
  color: #1c0a07;
  background: none;
  line-height: inherit;
  border-bottom: 1px solid #1c0a0766;
}
a.tag:hover,
.listbox .heading a.tag:visited:hover {
  background: #1c0a07;
  color: #fff4da;
}
#main li.relationships a.tag,
#main dd.relationship a.tag {
  background: none;
  font-weight: 700;
  border-bottom: 2px solid #1c0a07;
}
#main li.relationships a.tag:hover,
#main dd.relationship a.tag:hover {
  background: #1c0a07;
}
#main li.warnings a.tag {
  color: #a81f07;
  font-weight: 700;
  border-bottom: 2px solid #a81f07;
}
#main li.warnings a.tag:hover {
  color: #fff;
  background: #a81f07;
}
#main li.blurb:has(.warning-no) ul.tags li.warnings:not(:has(.showme)),
#main li.blurb:has(.warning-choosenotto) ul.tags li.warnings:not(:has(.showme)) {
  display: none;
}
#main li.blurb>blockquote {
  margin-top: .8em;
  margin-bottom: 1em;
  padding: 0;
  border: 0;
  background: none;
  box-shadow: none;
  text-align: left;
  line-height: 1.5;
}
#main li.blurb>blockquote>* {
  margin: 0 0 .6em;
  font-size: 1.06em;
}
#main li.blurb>blockquote>:last-child {
  margin-bottom: 0;
}
#main li.blurb>ul.series {
  margin-top: -.2em;
  margin-bottom: 1em;
}
#main li.blurb>ul.series li {
  display: block;
  margin: .2em 0;
  padding: 0;
  font-size: .97em;
}
#main li.blurb>p.type {
  margin-top: .6em;
  margin-bottom: 0;
  font-size: .95em;
}
#main li.blurb>dl.stats {
  display: flex;
  flex-wrap: wrap;
  align-content: flex-start;
  column-gap: 1.6em;
  float: none;
  clear: none;
  min-width: 105px;
  margin: 0;
  padding: .35em 0 0;
  border: 0;
  background: none;
  text-align: left;
  font-size: 1em;
  line-height: 1.55;
}
#main li.blurb>dl.stats>dt[class] {
  position: absolute;
  width: 1px;
  height: 1px;
  min-width: 0;
  margin: 0;
  padding: 0;
  overflow: hidden;
  clip: rect(0 0 0 0);
}
#main li.blurb>dl.stats>dt:not([class]) {
  flex: 0 0 auto;
  margin: 0 .4em 0 0;
  padding: 0;
}
#main li.blurb>dl.stats>dd {
  display: block;
  text-align: right;
  flex: 1 1 88.5px;
  box-sizing: border-box;
  margin: 0;
  padding: 0;
  font-size: .96em;
  font-weight: 700;
  white-space: nowrap;
}
#main li.blurb>dl.stats>dd:not([class]) {
  flex: 0 0 auto;
  margin-right: 1em;
}
#main li.blurb>dl.stats>dd[class]:before {
  float: left;
  margin-right: .7em;
  font-weight: 400;
}
li.blurb>dl.stats>dd.language:before {
  content: "Language";
}
li.blurb>dl.stats>dd.words:before {
  content: "Words";
}
li.blurb>dl.stats>dd.chapters:before {
  content: "Chapters";
}
li.blurb>dl.stats>dd.collections:before {
  content: "Collections";
}
li.blurb>dl.stats>dd.comments:before {
  content: "Comments";
}
li.blurb>dl.stats>dd.bookmarks:before {
  content: "Bookmarks";
}
li.blurb>dl.stats>dd.hits:before {
  content: "Hits";
}
li.blurb>dl.stats>dd.works:before {
  content: "Works";
}
li.blurb>dl.stats>dd.prompts:before {
  content: "Prompts";
}
li.blurb>dl.stats>dd.subscriptions:before {
  content: "Subscriptions";
}
li.blurb>dl.stats>dd.fandoms:before {
  content: "Fandoms";
}
li.blurb>dl.stats>dd.inspired:before {
  content: "Inspired";
}
#main li.blurb>dl.stats>dd.kudos {
  text-align: left;
  order: -1;
  flex: 1 0 100%;
  margin: 0 0 .1em;
  font-family: Impact,Haettenschweiler,"DIN Condensed","Arial Narrow Bold",Anton,"Avenir Next Condensed","Roboto Condensed","sans-serif-condensed","Liberation Sans Narrow",sans-serif;
  font-weight: 700;
  font-synthesis: none;
  font-size: 3.29em;
  line-height: 1;
  letter-spacing: -.01em;
}
#main li.blurb>dl.stats>dd.kudos:after {
  content: "kudos";
  display: block;
  margin: .12em 0 .5em;
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif;
  font-size: 15.3px;
  font-weight: 700;
  letter-spacing: 0;
  line-height: 1.3;
}
#main li.blurb>dl.stats>dd.language {
  order: 9;
}
#main li.blurb>dl.stats>dd a {
  border: 0;
  color: #1c0a07;
}
#main li.blurb>dl.stats>dd a:hover {
  background: none;
  color: #a81f07;
}
.own,
.draft,
.unread,
.child,
.unwrangled,
.unreviewed {
  background: none;
  opacity: 1;
}
li.own.blurb,
li.draft.blurb,
li.unread.blurb {
  background-color: #fae0b0;
  border: 0;
  border-radius: 0;
  padding: 1.9em 4.6% 1.5em;
}
li.own.blurb:before {
  background: #5a3a2e;
}
li.own.blurb:after {
  background: #0a0302;
}
li.draft.blurb,
li.blurb:has(>.header>.required-tags):has(>.caution) {
  outline: 2.25px dashed #1c0a07;
  outline-offset: -6.75px;
}
#main li.blurb>ul.actions,
#main li.blurb>p.actions {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: flex-start;
  column-gap: .6em;
  float: none;
  clear: both;
  margin: 0;
  padding-top: 1.2em;
  text-align: left;
}
#main li.blurb>ul.actions li {
  margin: 0;
  padding: 0;
}
#main li.blurb>.notice {
  margin-top: .9em;
  margin-bottom: .1em;
}
li.blurb.mystery {
  background-color: #1c0a07;
  background-image: none;
}
li.blurb.mystery:before {
  background: #5a3a2e;
}
li.blurb.mystery:after {
  background: #0a0302;
}
#main li.mystery>.header,
#main li.mystery>blockquote {
  padding-left: 5.4em;
}
#main li.mystery .header h4.heading {
  font-family: Impact,Haettenschweiler,"DIN Condensed","Arial Narrow Bold",Anton,"Avenir Next Condensed","Roboto Condensed","sans-serif-condensed","Liberation Sans Narrow",sans-serif;
  font-weight: 700;
  font-synthesis: none;
  font-size: 2.26em;
  line-height: 1.02;
  text-transform: uppercase;
  color: #fff4da;
}
#main li.mystery .header h5.heading,
#main li.mystery .header h5.heading a,
#main li.mystery>blockquote {
  color: #fff4da;
}
#main li.mystery .header h5.heading a {
  border-bottom: 2px solid #fff4da;
}
#main li.mystery .header>.icon {
  position: absolute;
  left: 4.6%;
  top: 1.6em;
  width: 4em;
  height: 5em;
  margin: 0;
  background: none;
}
#main li.mystery .header>.icon:before {
  content: "?";
  font-family: Impact,Haettenschweiler,"DIN Condensed","Arial Narrow Bold",Anton,"Avenir Next Condensed","Roboto Condensed","sans-serif-condensed","Liberation Sans Narrow",sans-serif;
  font-weight: 700;
  font-synthesis: none;
  font-size: 5em;
  line-height: .9;
  color: #f23f1e;
}
#main li.picture>.header,
#main li.picture>.header~*:not(.landmark) {
  padding-left: 5.6em;
}
#main li.picture .header .icon,
#main li.picture .header>.icon {
  position: absolute;
  left: 4.6%;
  top: 2.1em;
  width: 4em;
  height: 4em;
  margin: 0;
}
#main li.picture .header .icon a,
#main li.picture .header .icon img {
  position: static;
  display: block;
  width: 4em;
  height: 4em;
  margin: 0;
  padding: 0;
  border: 0;
}
#main li.picture .header>.icon {
  box-shadow: 0 0 0 3px #1c0a07;
  background: #f23f1e;
}
#main li.picture .header .name {
  font-size: .92em;
}
#main li.picture ul.mods {
  margin: .2em 0;
}
#main p.status {
  margin: .2em 0;
  font-size: .95em;
}
#main .bookmark p.status {
  position: static;
  display: flex;
  align-items: center;
  column-gap: 1em;
  width: auto;
  height: auto;
  margin: 0 0 .9em;
}
#main .bookmark p.status a,
#main .bookmark p.status span {
  display: block;
  position: static;
  width: auto;
  height: auto;
  margin: 0;
  padding: 0;
  border: 0;
  background: none;
  color: #1c0a07;
}
#main .bookmark p.status a>span {
  padding: .22em .7em .3em;
  box-shadow: inset 0 0 0 2px #1c0a07;
  font-size: .9em;
  font-weight: 700;
  line-height: 1.35;
}
#main .bookmark p.status span.rec {
  padding: .1em .6em .16em;
  background: #a81f07;
  box-shadow: none;
  color: #fff;
  font-family: Impact,Haettenschweiler,"DIN Condensed","Arial Narrow Bold",Anton,"Avenir Next Condensed","Roboto Condensed","sans-serif-condensed","Liberation Sans Narrow",sans-serif;
  font-weight: 700;
  font-synthesis: none;
  font-size: 1.52em;
  line-height: 1.15;
}
#main .bookmark p.status span.private {
  background: #1c0a07;
  color: #fff4da;
}
#main .bookmark p.status span.hidden {
  display: block;
  background: #a81f07;
  box-shadow: none;
  color: #fff;
}
#main .bookmark p.status span.text {
  font-size: 1em;
  color: inherit;
  background: none;
}
#main .bookmark p.status span.count {
  line-height: 1.4;
  text-align: left;
}
#main .bookmark p.status span.count a {
  display: inline;
  font-size: 0;
}
#main .bookmark p.status span.count a:after {
  content: "All bookmarks";
  font-size: 12.6px;
  font-weight: 700;
  border-bottom: 2px solid #1c0a07;
}
#main li.blurb .user.module,
#main li.blurb>.recent {
  clear: both;
  margin: 0;
  border: 0;
  padding: 1.4em 0 0;
  overflow: visible;
}
#main li.blurb .user.module:before {
  content: "";
  display: block;
  height: 3px;
  margin: 0 0 1.1em;
  background: #1c0a07;
}
#main li.blurb .user h5.byline {
  margin: 0;
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif;
  font-size: 1em;
  font-weight: 400;
  line-height: 1.4;
}
#main li.blurb .user h5.byline a {
  border: 0;
  font-weight: 700;
  color: #a81f07;
}
#main li.blurb .user p.datetime {
  margin: .1em 0 .3em;
}
#main li.blurb .user h6.meta {
  display: inline;
  margin: 0 .35em 0 0;
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif;
  font-size: .95em;
  font-weight: 400;
}
#main li.blurb .user ul.meta {
  display: inline;
  margin: 0;
  font-family: inherit;
  font-size: 1em;
  line-height: 1.6;
}
#main li.blurb blockquote.notes {
  float: none;
  width: auto;
  margin: .8em 0 .2em;
  padding: 0 0 0 1.1em;
  border: 0;
  border-left: 4px solid #a81f07;
  background: none;
  box-shadow: none;
  font-size: 1.12em;
  font-weight: 700;
  line-height: 1.4;
}
#main li.blurb blockquote.notes p {
  margin: .3em 0;
}
#main li.blurb .user ul.actions {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  column-gap: .6em;
  float: none;
  margin: .9em 0 0;
  text-align: left;
}
#main li.blurb .recent ol.index {
  padding: 0;
}
#main li.user.short {
  float: none;
  margin: 0 0 1em;
  padding: .9em 0 0;
  background: none;
  box-shadow: none;
  transform: none;
  border-top: 3px solid #1c0a07;
}
#main li.user.short:before,
#main li.user.short:after {
  content: none;
}
#main li.user.short>.header {
  flex-direction: row;
  flex-wrap: wrap;
  align-items: center;
  column-gap: 1em;
  float: none;
  width: auto;
}
#main li.user.short .header h5.byline {
  margin: 0;
}
#main li.user.short .header h5.byline a {
  font-weight: 700;
}
#main li.user.short .header p.status,
#main li.user.short p.datetime {
  margin: 0;
}
#main li.user.short>blockquote {
  float: none;
  width: auto;
}
#main li.blurb li.user.short>ul.tags,
#main li.blurb li.user.short>ul.meta {
  display: inline;
  float: none;
  clear: none;
  width: auto;
  margin: 0;
}
#main li.user.short>h6.meta {
  display: inline;
  margin: 0 .35em 0 0;
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif;
  font-size: .95em;
  font-weight: 400;
}
#main p.message {
  margin: 0;
}
#main .dynamic:empty {
  display: none;
}
#main h4.viewed {
  margin: 0;
  padding: 0;
  background: none;
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif;
  font-size: 1em;
  font-weight: 400;
  line-height: 1.45;
}
#main h4.viewed span {
  font-weight: 700;
}
#main li.deleted.blurb .user {
  padding-top: 0;
}
#main li.deleted.blurb .user:before {
  content: none;
}
#main.filtered {
  display: flex;
  flex-wrap: wrap;
  align-items: flex-start;
  column-gap: 3.4%;
}
#main.filtered>* {
  flex: 0 0 100%;
  box-sizing: border-box;
}
#main.filtered>.landmark {
  position: absolute;
}
#main.filtered>ol.index,
#main.filtered>form.inbox {
  flex: 4 1 420px;
  min-width: 0;
}
#main form.filters {
  display: block;
  flex: 1 1 199.5px;
  position: relative;
  top: auto;
  right: auto;
  float: none;
  clear: none;
  width: auto;
  min-width: 0;
  max-width: none;
  z-index: 1;
  margin: 22.5px 4.6% 3em 0;
  padding: 1.6em 1.6em 1.8em;
  font-size: 1em;
  background: #1c0a07;
  color: #fff4da;
}
#main.filtered:has(>ol.index) form.filters {
  margin-right: 2.6%;
}
#main form.filters:before {
  content: "";
  display: block;
  position: absolute;
  left: 0;
  right: 0;
  top: auto;
  bottom: 100%;
  width: auto;
  height: 4.6vw;
  max-height: 22.5px;
  background: #5a3a2e;
  transform: skewX(-45deg);
  transform-origin: 0 100%;
}
#main form.filters:after {
  content: "";
  display: block;
  position: absolute;
  top: 0;
  bottom: 0;
  left: 100%;
  right: auto;
  width: 4.6vw;
  max-width: 22.5px;
  height: auto;
  background: #0a0302;
  transform: skewY(-45deg);
  transform-origin: 0 0;
  visibility: visible;
}
#main form.filters fieldset {
  margin: 0;
  padding: 0;
  border: 0;
  background: none;
  box-shadow: none;
}
#main form.filters legend {
  display: block;
  float: left;
  width: 100%;
  height: auto;
  margin: 0 0 .1em;
  padding: 0;
  opacity: 1;
  background: none;
  box-shadow: none;
  font-family: Impact,Haettenschweiler,"DIN Condensed","Arial Narrow Bold",Anton,"Avenir Next Condensed","Roboto Condensed","sans-serif-condensed","Liberation Sans Narrow",sans-serif;
  font-weight: 700;
  font-synthesis: none;
  font-size: 0;
  line-height: 1;
  color: #fff4da;
}
#main form.filters legend:after {
  content: "Filters";
  font-size: 34.5px;
  text-transform: uppercase;
}
#main form.filters fieldset>dl,
#main form.filters dd.group>dl {
  clear: both;
  display: block;
  margin: 0;
  padding: 0;
  border: 0;
  background: none;
  box-shadow: none;
}
#main form.filters dt,
#main form.filters dd {
  display: block;
  float: none;
  clear: none;
  box-sizing: border-box;
  width: auto;
  min-width: 0;
  max-width: none;
  margin: 0;
  padding: 0;
  border: 0;
  background: none;
  color: #fff4da;
}
#main form.filters dd.hidden,
#main form.filters dt.landmark,
#main form.filters fieldset>dl>dd.submit:first-of-type:not(:last-of-type) {
  display: none;
}
#main form.filters fieldset>dl>dt:not(.heading):not(.filter-toggle):not(.landmark),
#main form.filters dd.group>dl>dt:not(.heading):not(.filter-toggle):not(.landmark) {
  margin: 1.1em 0 .4em;
  font-size: 1em;
  font-weight: 700;
}
#main form.filters dt label {
  margin: 0;
  font-weight: 700;
  color: #fff4da;
}
#main form.filters dt.heading {
  margin: 1.5em 0 .5em;
}
#main form.filters dt.heading h4.heading {
  display: inline;
  margin: 0;
  padding: 0;
  font-size: 1.59em;
  text-transform: uppercase;
  color: #ff8a66;
}
#main form.filters dt.filter-toggle {
  border-top: 2px solid #6a4a3c;
}
#main form.filters .expander {
  display: block;
  box-sizing: border-box;
  width: 100%;
  height: auto;
  min-height: 0;
  margin: 0;
  padding: .72em 0;
  border: 0;
  background: none;
  box-shadow: none;
  transform: none;
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif;
  font-size: 1.02em;
  font-weight: 700;
  line-height: 1.3;
  text-align: left;
  color: #fff4da;
  cursor: pointer;
}
#main form.filters .expander:hover {
  color: #ff8a66;
}
#main form.filters .expander .landmark {
  position: absolute;
}
#main form.filters .expander:after {
  content: "+";
  float: right;
  font-size: 1.22em;
  line-height: 1;
}
#main form.filters .expanded .expander:after {
  content: "\2013";
}
#main form.filters dd.expandable {
  padding: 0 0 .9em;
}
#main form.filters ul {
  margin: 0;
  padding: 0;
}
#main form.filters li {
  display: block;
  margin: .6em 0;
  padding: 0;
  font-size: 1em;
  line-height: 1.35;
}
#main form.filters li label {
  display: flex;
  align-items: flex-start;
  margin: 0;
  color: #fff4da;
  font-size: .97em;
  font-weight: 400;
  cursor: pointer;
}
#main form.filters .indicator {
  flex: none;
  width: 1.5em;
  height: .75em;
  margin: .3em .75em 0 0;
  background: #6a4a3c;
  transition: transform .2s ease;
}
#main form.filters .indicator:before {
  content: none;
}
#main form.filters input:checked+.indicator {
  background: #fae0b0;
  box-shadow: 0 -3px 0 #fff,3px 0 0 #cf8b45;
}
#main form.filters dd.exclude input:checked+.indicator {
  background: #f23f1e;
  box-shadow: 0 -3px 0 #ff8a66,3px 0 0 #a81f07;
}
#main form.filters input:checked+.indicator+span {
  font-weight: 700;
}
#main form.filters input:focus-visible+.indicator {
  outline: 2.25px solid #ff8a66;
  outline-offset: 3px;
}
#main form.filters input:focus+.indicator+span {
  outline: 0;
}
#main form.filters select,
#main form.filters input[type="text"] {
  display: block;
  box-sizing: border-box;
  width: 100%;
  min-width: 0;
  height: 2.7em;
  margin: 0;
  padding: 0 .6em;
  border: 0;
  border-radius: 0;
  background-color: #fae0b0;
  box-shadow: none;
  color: #1c0a07;
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif;
  font-size: 1em;
  font-weight: 700;
}
#main form.filters ul.autocomplete {
  display: block;
}
#main form.filters li.input {
  margin: 0;
}
#main form.filters li.added {
  display: inline-block;
  margin: 0 .35em .45em 0;
  padding: .2em .6em .28em;
  background: #fae0b0;
  color: #1c0a07;
  font-size: .92em;
  font-weight: 700;
}
#main form.filters dd.exclude li.added {
  background: #f23f1e;
}
#main form.filters dd.submit {
  margin: 1.5em 0 0;
}
#main form.filters dd.submit input {
  width: 100%;
  height: auto;
  min-height: 0;
  margin: 0;
  padding: .42em .3em .5em;
  background: #f23f1e;
  color: #1c0a07;
  font-size: 1.55em;
  line-height: 1.1;
  text-transform: uppercase;
  text-align: center;
}
#main form.filters dd.submit input:hover {
  background: #fff4da;
  color: #1c0a07;
}
#main form.filters dl.range {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  column-gap: .7em;
  margin: 0;
  padding: 0;
  border: 0;
  background: none;
  box-shadow: none;
}
#main form.filters dl.range dd {
  flex: 1 1 4.6em;
}
#main form.filters dl.range dt {
  margin: .2em 0;
}
#main form.filters p.footnote {
  float: none;
  margin: 1em 0 0;
  padding: 0;
  text-align: center;
  font-size: 1em;
}
#main form.filters p.footnote a {
  color: #fff4da;
  border-bottom: 2px solid #fff4da;
}
#main form.filters fieldset>div,
#main form.filters p.narrow-shown {
  display: none;
}
#main form.filters .question a:hover {
  background: none;
}
#main .work.navigation>li {
  position: static;
}
#main .work.navigation>li.download {
  display: block;
  padding: 0;
  border: 0;
  background: none;
}
#main ul.work.navigation {
  position: relative;
  z-index: 3;
  margin: 2em 0 3em;
}
.secondary {
  padding: .6em 1em;
  border: 0;
  border-radius: 0;
  background: #1c0a07;
  box-shadow: none;
  color: #fff4da;
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif;
  z-index: 60;
  overflow: visible;
  text-align: left;
}
.javascript .work.navigation .secondary,
.javascript .work.navigation .download .secondary,
.work.navigation .download .secondary {
  box-sizing: border-box;
  left: 0;
  right: 0;
  top: 100%;
  width: auto;
  margin: .3em 0 0;
  padding: .9em 1.4em 1em;
  border: 0;
  background: #1c0a07;
  box-shadow: none;
}
#main .work.navigation .secondary:not(.hidden) {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  column-gap: 1.4em;
}
#main .secondary li {
  margin: .2em 0;
  padding: 0;
}
#main .secondary p {
  margin: 0;
  padding: 0;
  display: flex;
  align-items: center;
  column-gap: .5em;
}
#main .secondary select {
  min-width: 9em;
  max-width: 15em;
}
#main .secondary a,
#main .secondary input[type="submit"] {
  display: inline-block;
  width: auto;
  height: auto;
  min-height: 0;
  margin: 0;
  padding: 0;
  background: none;
  font-family: Impact,Haettenschweiler,"DIN Condensed","Arial Narrow Bold",Anton,"Avenir Next Condensed","Roboto Condensed","sans-serif-condensed","Liberation Sans Narrow",sans-serif;
  font-weight: 700;
  font-synthesis: none;
  font-size: 1.26em;
  color: #fff4da;
  border: 0;
}
#main .secondary a:hover,
#main .secondary input[type="submit"]:hover {
  color: #ff8a66;
  background: none;
}
#main .wrapper:has(>table),
#main .wrapper:has(>.meta) {
  box-shadow: none;
}
dl.meta {
  margin: 0;
  padding: 1.6em 4.6% 1.5em;
  border: 0;
  overflow: visible;
  font-size: 1em;
  line-height: 1.5;
}
dl.meta:has(.wrapper) {
  padding: 0;
}
#main dl.meta {
  display: flow-root;
  position: relative;
  margin: 33px 4.6% 3em 0;
  background-color: #fae0b0;
}
#main dl.meta:before {
  content: "";
  display: block;
  position: absolute;
  left: 0;
  right: 0;
  top: auto;
  bottom: 100%;
  width: auto;
  height: 4.6vw;
  max-height: 22.5px;
  background: #fff4da;
  transform: skewX(-45deg);
  transform-origin: 0 100%;
}
#main dl.meta:after {
  content: "";
  display: block;
  position: absolute;
  top: 0;
  bottom: 0;
  left: 100%;
  right: auto;
  width: 4.6vw;
  max-width: 22.5px;
  height: auto;
  background: #cf8b45;
  transform: skewY(-45deg);
  transform-origin: 0 0;
  visibility: visible;
}
#main .meta dt {
  box-sizing: border-box;
  padding: .12em 1em .12em 0;
  border: 0;
  font-weight: 700;
}
#main .meta dd {
  margin-bottom: .3em;
  padding: .12em 0;
}
#main .meta dd blockquote {
  margin: 0;
}
#main .meta dd blockquote p {
  margin: 0 0 .4em;
}
#main dl.work.meta {
  transition: transform .35s ease-out;
}
#main dl.work.meta:hover {
  transform: none;
}
#main dd.warning a.tag {
  font-weight: 700;
}
#main dl.meta dl.stats {
  display: flex;
  flex-wrap: wrap;
  margin: 0;
  padding: 0;
  border: 0;
  background: none;
  text-align: left;
}
#main dl.meta dl.stats:before,
#main dl.meta dl.stats:after {
  content: none;
}
#main .meta .stats dl dt,
#main .meta .stats dl dd {
  float: none;
  width: auto;
  min-width: 0;
  margin: 0;
  padding: 0 .35em 0 0;
  font-weight: 400;
}
#main .meta .stats dl dd {
  padding-right: 1.1em;
  font-weight: 700;
}
#main .meta dl.stats dd:before {
  content: none;
}
span.series .divider {
  color: #1c0a07;
}
#main #work-skin.wrapper,
#work-skin.wrapper {
  overflow: visible;
}
#workskin {
  position: relative;
  box-sizing: border-box;
  max-width: none;
  margin: 22.5px 4.6% 0 0;
  padding: 3.8em 9.5% 4.6em;
  overflow: visible;
  font-size: 1.08em;
  background-color: #fff6e2;
}
#workskin:before {
  content: "";
  display: block;
  position: absolute;
  left: 0;
  right: 0;
  top: auto;
  bottom: 100%;
  width: auto;
  height: 4.6vw;
  max-height: 25.5px;
  background: #fff;
  transform: skewX(-45deg);
  transform-origin: 0 100%;
}
#workskin:after {
  content: "";
  display: block;
  position: absolute;
  top: 0;
  bottom: 0;
  left: 100%;
  right: auto;
  width: 4.6vw;
  max-width: 25.5px;
  height: auto;
  background: #e2ac68;
  transform: skewY(-45deg);
  transform-origin: 0 0;
  visibility: visible;
}
#workskin .preface,
#workskin div.preface {
  margin: 0;
  padding: 0;
  border: 0;
}
#workskin .preface .module {
  padding: 0;
  min-height: 0;
}
#main #workskin h2.title {
  margin: 0 0 .16em -.03em;
  padding: 0;
  text-align: left;
  font-size: 14.2vmin;
  line-height: .98;
  letter-spacing: -.01em;
  color: #1c0a07;
  text-wrap: balance;
  hyphens: auto;
}
#main #workskin h3.byline {
  margin: 0;
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif;
  font-size: 1.12em;
  font-weight: 700;
  text-align: left;
  text-transform: none;
  color: #1c0a07;
}
#main #workskin h3.byline a {
  color: #a81f07;
  border-bottom: 2px solid #a81f07;
}
#main #workskin h3.byline a:hover {
  background: #a81f07;
  color: #fff;
}
#main #workskin .module h3.heading {
  margin: 1.6em 0 .2em;
  padding: 0;
  border: 0;
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif;
  font-size: 1.02em;
  font-weight: 700;
  line-height: 1.35;
  text-transform: none;
  color: #1c0a07;
}
#workskin .preface blockquote,
#workskin .preface .userstuff {
  margin: 0;
  padding: 0;
  border: 0;
  background: none;
  box-shadow: none;
  font-size: 1em;
  line-height: 1.55;
}
#workskin .preface.group>.summary blockquote {
  font-size: 1.18em;
  line-height: 1.42;
}
#workskin .preface p {
  margin: .5em 0;
}
#workskin ul.associations,
#workskin .series ul,
#workskin .children ul {
  margin: .3em 0;
  padding: 0;
}
#workskin .preface li {
  margin: .25em 0;
}
#main #chapters h3.title {
  position: relative;
  z-index: 1;
  margin: 2.2em -15.5% 1.6em -14.5%;
  padding: .42em 14.5% .5em;
  border: 0;
  background: #1c0a07;
  text-align: left;
  font-size: 1.89em;
  line-height: 1.1;
  text-transform: none;
  color: #fff4da;
  text-wrap: balance;
}
#main #chapters h3.title:before {
  content: "";
  display: block;
  position: absolute;
  left: 0;
  right: 0;
  top: auto;
  bottom: 100%;
  width: auto;
  height: 4.6vw;
  max-height: 19.5px;
  background: #5a3a2e;
  transform: skewX(-45deg);
  transform-origin: 0 100%;
}
#main #chapters h3.title:after {
  content: "";
  display: block;
  position: absolute;
  top: 0;
  bottom: 0;
  left: 100%;
  right: auto;
  width: 4.6vw;
  max-width: 19.5px;
  height: auto;
  background: #0a0302;
  transform: skewY(-45deg);
  transform-origin: 0 0;
  visibility: visible;
}
#main #chapters h3.title a {
  border: 0;
  background: none;
  color: #ff8a66;
}
#main #chapters h3.title a:hover {
  color: #fff4da;
}
#workskin .chapter .preface {
  margin-bottom: .8em;
}
#chapters>.userstuff,
#chapters .chapter>.userstuff {
  margin-top: 2.2em;
  font-size: 1.06em;
  line-height: 1.68;
  color: #1c0a07;
  overflow-x: auto;
  overflow-y: hidden;
}
#chapters .userstuff p {
  margin: 0 0 1.05em;
}
#chapters>.userstuff>p:first-of-type,
#chapters .chapter>.userstuff>p:first-of-type {
  min-height: 6em;
}
#chapters>.userstuff>p:first-of-type:first-letter,
#chapters .chapter>.userstuff>p:first-of-type:first-letter {
  float: left;
  margin: .05em .14em 0 0;
  font-family: Impact,Haettenschweiler,"DIN Condensed","Arial Narrow Bold",Anton,"Avenir Next Condensed","Roboto Condensed","sans-serif-condensed","Liberation Sans Narrow",sans-serif;
  font-weight: 700;
  font-synthesis: none;
  font-size: 5em;
  line-height: .86;
  color: #a81f07;
}
.userstuff hr,
#workskin .userstuff hr {
  box-sizing: border-box;
  width: 315px;
  max-width: 100%;
  height: auto;
  margin: 1.4em auto 1.8em;
  border: 0;
  background-color: #0000;
  aspect-ratio: 420/150;
  background-repeat: no-repeat;
}
.userstuff blockquote,
.userstuff address {
  margin: 1.6em 0;
  padding: .9em 1.3em;
  border: 0;
  border-left: 6px solid #1c0a07;
  background: #1c0a0712;
  font-size: 1em;
}
#chapters .userstuff blockquote {
  margin: 2em 0;
  padding: 1.1em 1.4em 1.2em;
  border: 0;
  background: #f23f1e;
  font-size: 1.1em;
  font-weight: 700;
  line-height: 1.45;
  color: #1c0a07;
}
.userstuff blockquote p,
#chapters .userstuff blockquote p {
  margin: .3em 0;
}
.userstuff h1,
.userstuff h2,
.userstuff h3,
.userstuff h4,
.userstuff h5,
.userstuff h6 {
  display: block;
  margin: 1.3em 0 .5em;
  padding: 0;
  border: 0;
  font-family: Impact,Haettenschweiler,"DIN Condensed","Arial Narrow Bold",Anton,"Avenir Next Condensed","Roboto Condensed","sans-serif-condensed","Liberation Sans Narrow",sans-serif;
  font-weight: 700;
  font-synthesis: none;
  font-size: 1.52em;
  line-height: 1.1;
  color: #1c0a07;
  text-align: inherit;
}
.userstuff h1 {
  font-size: 2.18em;
}
#main .userstuff h2 {
  margin: 1.3em 0 .5em;
  font-size: 1.89em;
  color: #1c0a07;
}
#main .userstuff h3 {
  font-size: 1.67em;
  color: #1c0a07;
  text-transform: none;
}
.userstuff td,
.userstuff th {
  padding: .45em .7em;
  border-bottom: 2px solid #1c0a0733;
}
#main div.afterword {
  margin: 0;
}
#feedback {
  position: relative;
  z-index: 2;
  margin: 3.6em 0 0;
}
#main #feedback>ul.actions {
  column-gap: 2em;
  margin: 0 4.6% 1.6em 0;
}
#main #feedback>ul.actions>li:has(#kudo_submit) {
  position: relative;
  background: #1c0a07;
  margin: 1.7em 1.4em .7em 0;
  transition: transform .3s ease;
}
#main #feedback>ul.actions>li:has(#kudo_submit):before {
  content: "";
  display: block;
  position: absolute;
  left: 0;
  right: 0;
  top: auto;
  bottom: 100%;
  width: auto;
  height: 4.6vw;
  max-height: 16.5px;
  background: #5a3a2e;
  transform: skewX(-45deg);
  transform-origin: 0 100%;
}
#main #feedback>ul.actions>li:has(#kudo_submit):after {
  content: "";
  display: block;
  position: absolute;
  top: 0;
  bottom: 0;
  left: 100%;
  right: auto;
  width: 4.6vw;
  max-width: 16.5px;
  height: auto;
  background: #0a0302;
  transform: skewY(-45deg);
  transform-origin: 0 0;
  visibility: visible;
}
#main #kudo_submit {
  margin: 0;
  padding: .3em .8em .38em;
  border: 0;
  background: none;
  font-family: Impact,Haettenschweiler,"DIN Condensed","Arial Narrow Bold",Anton,"Avenir Next Condensed","Roboto Condensed","sans-serif-condensed","Liberation Sans Narrow",sans-serif;
  font-weight: 700;
  font-synthesis: none;
  font-size: 2.55em;
  line-height: 1.15;
  text-transform: uppercase;
  color: #fff4da;
}
#main #kudo_submit:hover {
  color: #ff8a66;
  background: none;
  transform: none;
}
#kudos p.kudos {
  min-height: 0;
  margin: 3em 0 0;
  padding: 0;
  background: none;
  font-size: 1.14em;
  font-weight: 700;
  line-height: 1.55;
}
#kudos p.kudos:before,
#comments_placeholder:before {
  content: "Felt the table shake";
  display: block;
  margin: 0 0 .12em;
  font-family: Impact,Haettenschweiler,"DIN Condensed","Arial Narrow Bold",Anton,"Avenir Next Condensed","Roboto Condensed","sans-serif-condensed","Liberation Sans Narrow",sans-serif;
  font-weight: 700;
  font-synthesis: none;
  font-size: 2.7em;
  line-height: 1.1;
  text-transform: uppercase;
  color: #fff4da;
}
#feedback>#kudos_message:empty {
  display: none;
}
#feedback>.kudos_notice {
  margin: 1.4em 0 0;
}
#comments_placeholder {
  margin: 3em 0 0;
}
#comments_placeholder:before {
  content: "Comments";
  margin: 0 0 .5em;
}
#main ol.thread {
  margin: 0;
  padding: 0;
}
#main ol.thread li:not(.comment):not(ul.actions>li) {
  display: block;
  margin: 0;
  padding: 0;
  list-style: none;
}
#main ol.thread ol.thread {
  margin: 0;
  padding-left: 7%;
}
div.comment,
li.comment {
  border: 0;
  background: none;
}
#main li.comment {
  display: flow-root;
  position: relative;
  margin: 22.5px 4.6% 3.4em 0;
  padding: 1.5em 4.6% 1.5em 6.9em;
  border: 0;
  background-color: #fae0b0;
  transition: transform .35s ease-out;
}
#main li.comment:before {
  content: "";
  display: block;
  position: absolute;
  left: 0;
  right: 0;
  top: auto;
  bottom: 100%;
  width: auto;
  height: 4.6vw;
  max-height: 19.5px;
  background: #fff4da;
  transform: skewX(-45deg);
  transform-origin: 0 100%;
}
#main li.comment:after {
  content: "";
  display: block;
  position: absolute;
  top: 0;
  bottom: 0;
  left: 100%;
  right: auto;
  width: 4.6vw;
  max-width: 19.5px;
  height: auto;
  background: #cf8b45;
  transform: skewY(-45deg);
  transform-origin: 0 0;
  visibility: visible;
}
#main li.comment:hover,
#main li.comment:focus-within {
  transform: none;
}
#main li.comment.unreviewed:before,
#main li.comment.unread:before {
  background: #5a3a2e;
}
#main li.comment.unreviewed:after,
#main li.comment.unread:after {
  background: #0a0302;
}
.comment h4.byline:after {
  content: none;
}
#main .comment h4.byline {
  margin: 0;
  padding: 0;
  background: none;
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif;
  font-size: .96em;
  font-weight: 400;
  line-height: 1.4;
  color: #1c0a07;
}
#main .comment h4.byline a,
#main .comment h4.byline>span:first-child:not(.parent):not(.posted):not(.status) {
  border: 0;
  font-family: Impact,Haettenschweiler,"DIN Condensed","Arial Narrow Bold",Anton,"Avenir Next Condensed","Roboto Condensed","sans-serif-condensed","Liberation Sans Narrow",sans-serif;
  font-weight: 700;
  font-synthesis: none;
  font-size: 1.48em;
}
#main .comment h4.byline a:hover {
  background: none;
  color: #a81f07;
}
#main .comment h4.byline .parent a {
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif;
  font-size: 1em;
  font-weight: 700;
  border-bottom: 1px solid;
}
#main .comment .posted {
  float: none;
  margin-left: .5em;
}
#main .comment .role {
  font-weight: 400;
}
#main .comment div.icon {
  position: absolute;
  left: 1.9em;
  top: 1.7em;
  float: none;
  width: 3.9em;
  height: 3.9em;
  margin: 0;
  border: 0;
}
#main .comment div.icon a,
#main .comment div.icon img.icon,
#main .comment div.icon>span.icon {
  display: block;
  box-sizing: border-box;
  width: 3.9em;
  height: 3.9em;
  margin: 0;
  border: 0;
  background-color: #f23f1e;
}
#main .comment div.icon img.icon {
  box-shadow: 0 0 0 3px #1c0a07;
}
#main .comment div.icon>span.icon {
  background-image: linear-gradient(-24deg,#0000 41%,#1c0a07 41.5%,#1c0a07 58.5%,#0000 59%);
  background-size: 64% 100%;
  background-position: 50% 50%;
  background-repeat: no-repeat;
  box-shadow: 0 0 0 3px #1c0a07;
}
#main .comment blockquote.userstuff {
  min-height: 0;
  margin: .3em 0 0;
  padding: 0;
  border: 0;
  background: none;
  box-shadow: none;
  font-size: 1.06em;
  line-height: 1.5;
}
#main .comment blockquote.userstuff p {
  margin: .4em 0;
}
#main .comment .edited {
  margin: .5em 0 0;
  font-size: .88em;
}
#main .comment ul.actions {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  column-gap: 1.2em;
  float: none;
  margin: .7em 0 0;
  padding: 0;
  text-align: left;
}
#main .comment ul.actions li {
  display: block;
  margin: 0;
  padding: 0;
}
#main .comment ul.actions a,
#main .comment ul.actions input[type="submit"],
#main .comment ul.actions label {
  display: inline-block;
  margin: .15em 0;
  padding: 0;
  border-bottom: 2px solid #1c0a07;
  background: none;
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif;
  font-size: .97em;
  font-weight: 700;
  color: #1c0a07;
}
#main .comment ul.actions a:hover,
#main .comment ul.actions input[type="submit"]:hover {
  background: #1c0a07;
  color: #fff4da;
}
#main .index.comment {
  margin: 0;
}
span.unread,
.replied,
span.claimed,
.actions span.defaulted {
  display: inline-block;
  height: auto;
  margin: .15em 0;
  padding: .1em .6em .18em;
  border: 0;
  border-radius: 0;
  background: #1c0a07;
  color: #fff4da;
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif;
  font-size: .92em;
  font-weight: 700;
  line-height: 1.4;
}
span.replied {
  background: none;
  color: #1c0a07;
  box-shadow: inset 0 0 0 2px #1c0a07;
}
#feedback #add_comment,
#feedback #bookmark-form {
  position: relative;
  margin: 3.4em 4.6% 0 0;
  padding: 1.7em 4.6% 1.6em;
  background: #1c0a07;
  color: #fff4da;
}
#feedback #add_comment:before,
#feedback #bookmark-form:before {
  content: "";
  display: block;
  position: absolute;
  left: 0;
  right: 0;
  top: auto;
  bottom: 100%;
  width: auto;
  height: 4.6vw;
  max-height: 19.5px;
  background: #5a3a2e;
  transform: skewX(-45deg);
  transform-origin: 0 100%;
}
#feedback #add_comment:after,
#feedback #bookmark-form:after {
  content: "";
  display: block;
  position: absolute;
  top: 0;
  bottom: 0;
  left: 100%;
  right: auto;
  width: 4.6vw;
  max-width: 19.5px;
  height: auto;
  background: #0a0302;
  transform: skewY(-45deg);
  transform-origin: 0 0;
  visibility: visible;
}
#feedback #add_comment fieldset,
#feedback #bookmark-form fieldset,
#feedback .toggled form {
  margin: 0;
  padding: 0;
  border: 0;
  background: none;
  box-shadow: none;
  color: #fff4da;
}
#feedback #add_comment h4.heading,
#feedback #bookmark-form h4.heading {
  margin: 0;
  color: #fff4da;
}
#feedback #add_comment p,
#feedback #bookmark-form p {
  margin: .5em 0;
  padding: 0;
}
#feedback #add_comment p.footnote,
#feedback #bookmark-form p.footnote,
#feedback #add_comment p.character_counter,
#feedback #bookmark-form p.character_counter,
#feedback #add_comment dt,
#feedback #add_comment dt label,
#feedback #add_comment dd,
#feedback #bookmark-form dt,
#feedback #bookmark-form dt label,
#feedback #bookmark-form label {
  color: #fff4da;
}
#feedback #add_comment .submit input,
#feedback #bookmark-form .submit input {
  background: #f23f1e;
  color: #1c0a07;
  font-size: 1.37em;
}
#feedback #add_comment .submit input:hover,
#feedback #bookmark-form .submit input:hover {
  background: #fff4da;
}
#feedback #bookmark-form p.close a {
  background: #f23f1e;
  color: #1c0a07;
}
#main .post.comment {
  margin: 0;
}
#bookmark_form_placement {
  clear: both;
}
fieldset,
form dl,
fieldset dl dl,
fieldset fieldset fieldset,
fieldset fieldset dl dl,
dd.hideme,
form blockquote.userstuff {
  border: 0;
  box-shadow: none;
}
#main fieldset {
  position: relative;
  overflow: visible;
  margin: 22.5px 4.6% 3.4em 0;
  padding: 1.7em 4.6% 1.6em;
  border: 0;
  background: #fae0b0;
}
#main form:not(.filters):not(.inbox):not(.simple)>fieldset:before {
  content: "";
  display: block;
  position: absolute;
  left: 0;
  right: 0;
  top: auto;
  bottom: 100%;
  width: auto;
  height: 4.6vw;
  max-height: 19.5px;
  background: #fff4da;
  transform: skewX(-45deg);
  transform-origin: 0 100%;
}
#main form:not(.filters):not(.inbox):not(.simple)>fieldset:after {
  content: "";
  display: block;
  position: absolute;
  top: 0;
  bottom: 0;
  left: 100%;
  right: auto;
  width: 4.6vw;
  max-width: 19.5px;
  height: auto;
  background: #cf8b45;
  transform: skewY(-45deg);
  transform-origin: 0 0;
  visibility: visible;
}
#main fieldset fieldset {
  margin: .3em 0;
  padding: .6em 1em;
  background: #1c0a0712;
}
#main form dl,
#main fieldset dl,
#main fieldset dl dl {
  margin: 0;
  padding: 0;
  border: 0;
  background: none;
  box-shadow: none;
}
#main fieldset.actions,
#main fieldset.comments {
  margin: 0;
  padding: 0;
  background: none;
}
#main fieldset.actions {
  float: none;
  clear: both;
  margin: 0 0 .6em;
}
#main fieldset.actions ul {
  display: flex;
  flex-wrap: wrap;
  column-gap: .6em;
}
#main fieldset.actions ul li {
  margin: .2em 0;
  padding: 0;
}
form dt,
form.post dt {
  border: 0;
  box-sizing: border-box;
  padding: .5em 1em .2em 0;
  font-weight: 700;
  color: #1c0a07;
}
form dd {
  box-sizing: border-box;
  padding: .2em 0;
}
form dd.required {
  color: #1c0a07;
}
form dt.required label,
form dt.required {
  color: #a81f07;
}
form p {
  padding: .4em 0;
}
#main form.verbose legend,
#main .verbose form legend,
form.single legend,
.authentication legend {
  display: block;
  width: auto;
  height: auto;
  margin: 0 0 0 -.3em;
  padding: .24em .7em .3em;
  border: 0;
  background: #1c0a07;
  box-shadow: none;
  font-family: Impact,Haettenschweiler,"DIN Condensed","Arial Narrow Bold",Anton,"Avenir Next Condensed","Roboto Condensed","sans-serif-condensed","Liberation Sans Narrow",sans-serif;
  font-weight: 700;
  font-synthesis: none;
  font-size: 1.52em;
  line-height: 1.1;
  color: #fff4da;
  opacity: 1;
  position: relative;
  z-index: 2;
}
label {
  margin-right: .4em;
}
input,
textarea,
select {
  box-sizing: border-box;
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif;
  font-size: 1em;
  color: #1c0a07;
}
input,
textarea,
input[type="text"],
input[type="password"],
input[type="email"],
input[type="url"],
input[type="search"],
input[type="number"],
form.search input[type="text"] {
  padding: .5em .65em;
  border: 2px solid #1c0a07;
  border-radius: 0;
  background: #fff;
  box-shadow: none;
}
select {
  height: 2.6em;
  padding: 0 .5em;
  border: 2px solid #1c0a07;
  border-radius: 0;
  background-color: #fff;
  vertical-align: middle;
  font-weight: 700;
}
input[type="submit"] {
  border: 0;
  background: #1c0a07;
  color: #fff4da;
  font-family: Impact,Haettenschweiler,"DIN Condensed","Arial Narrow Bold",Anton,"Avenir Next Condensed","Roboto Condensed","sans-serif-condensed","Liberation Sans Narrow",sans-serif;
  font-weight: 700;
  font-synthesis: none;
}
input:focus,
select:focus,
textarea:focus {
  background-color: #fff;
  outline: 2.25px solid #f23f1e;
  outline-offset: 0;
}
input[type="checkbox"],
input[type="radio"] {
  width: 1.2em;
  height: 1.2em;
  padding: 0;
  border: 0;
  background: none;
  accent-color: #1c0a07;
  vertical-align: -.18em;
}
input[type="file"] {
  border: 0;
  background: none;
}
input[type="radio"]+label,
input[type="checkbox"]+label {
  padding-left: .4em;
}
#main fieldset ul li {
  margin: .4em 0;
}
select option {
  background: #fff;
  color: #1c0a07;
}
.required .autocomplete,
.autocomplete .notice {
  color: #1c0a07;
}
ul.autocomplete {
  margin: 0;
  padding: 0;
}
.autocomplete li.added,
.post .meta dd ul li.added {
  margin: 0 .4em .4em 0;
  padding: .22em .7em .3em;
  background: #1c0a07;
  color: #fff4da;
  font-size: .95em;
  font-weight: 700;
}
.autocomplete div.dropdown {
  background: none;
}
.autocomplete div.dropdown ul {
  margin: 0;
  padding: 0;
  border: 0;
  background: #1c0a07;
  box-shadow: none;
  color: #fff4da;
}
.autocomplete .dropdown ul li {
  margin: 0;
  padding: .5em .8em;
  color: #fff4da;
}
.autocomplete .dropdown ul li:hover,
.autocomplete .dropdown li.selected {
  background: #f23f1e;
  color: #1c0a07;
}
p.character_counter {
  margin: .2em 0;
  font-size: .88em;
}
.comment .character_counter {
  float: none;
}
#main p.submit,
#main .submit.actions,
#main fieldset .actions {
  float: none;
  text-align: right;
}
#main form>p.submit input,
#main form>fieldset>p.submit input,
#main form dd.submit input {
  padding: .32em .8em .42em;
  font-size: 1.52em;
  text-transform: uppercase;
}
#main dd.submit {
  clear: both;
  width: auto;
}
#main form p.footnote,
#main dd p.footnote,
.footnote {
  float: none;
  font-size: .9em;
  color: #1c0a07;
}
.LV_validation_message {
  position: relative;
  display: inline-block;
  margin: .6em 0 .3em;
}
.LV_invalid {
  padding: .35em .8em .42em;
  border: 0;
  border-radius: 0;
  background: #a81f07;
  box-shadow: none;
  color: #fff;
  font-weight: 700;
}
.LV_invalid:before {
  top: -.5em;
  border-width: 0 .55em .55em;
  border-color: #a81f07 #0000;
}
.LV_invalid_field,
input.LV_invalid_field:hover,
input.LV_invalid_field:active,
textarea.LV_invalid_field:hover,
textarea.LV_invalid_field:active {
  border: 2px solid #a81f07;
}
.ui-sortable li {
  float: none;
  width: auto;
  box-sizing: border-box;
  margin: 0 0 .5em;
  padding: .6em .9em;
  border: 0;
  background: #fae0b0;
  box-shadow: inset 0 -3.75px 0 #cf8b45;
}
.ui-sortable li:hover {
  border: 0;
  background: #fff4da;
  box-shadow: inset 0 -3.75px 0 #cf8b45;
}
.toggled form,
.dynamic form {
  padding: 1.2em;
  border: 0;
  background: #fae0b0;
  box-shadow: none;
}
#main .toggled form fieldset,
#main .dynamic form fieldset {
  margin: .4em 0;
  padding: 0;
  background: none;
}
#outer #main .toggled form>fieldset:before,
#outer #main .toggled form>fieldset:after,
#outer #main .dynamic form>fieldset:before,
#outer #main .dynamic form>fieldset:after,
#outer #main #add_comment form>fieldset:before,
#outer #main #add_comment form>fieldset:after,
#outer #main #bookmark-form form>fieldset:before,
#outer #main #bookmark-form form>fieldset:after,
#outer #main .header form>fieldset:before,
#outer #main .header form>fieldset:after,
#outer #main li.blurb form>fieldset:before,
#outer #main li.blurb form>fieldset:after,
#outer #main li.comment form>fieldset:before,
#outer #main li.comment form>fieldset:after {
  content: none;
}
div.dynamic {
  background: none;
}
#main .header form fieldset {
  margin: 0;
  padding: 0;
  background: none;
}
#main .rtf-html-switch li {
  display: inline-block;
  margin-right: 1em;
}
#main .confirm input[type="text"],
#main .confirm input[type="password"] {
  padding: .5em .65em;
}
#loginform {
  position: relative;
  margin: 34.5px 4.6% 2em 0;
  padding: 1.7em 4.6%;
  background: #fae0b0;
}
#loginform:before {
  content: "";
  display: block;
  position: absolute;
  left: 0;
  right: 0;
  top: auto;
  bottom: 100%;
  width: auto;
  height: 4.6vw;
  max-height: 19.5px;
  background: #fff4da;
  transform: skewX(-45deg);
  transform-origin: 0 100%;
}
#loginform:after {
  content: "";
  display: block;
  position: absolute;
  top: 0;
  bottom: 0;
  left: 100%;
  right: auto;
  width: 4.6vw;
  max-width: 19.5px;
  height: auto;
  background: #cf8b45;
  transform: skewY(-45deg);
  transform-origin: 0 0;
  visibility: visible;
}
#dashboard,
#dashboard.own {
  flex: 1 1 150px;
  position: relative;
  float: none;
  clear: none;
  box-sizing: border-box;
  width: auto;
  min-width: 0;
  max-width: none;
  margin: 46.5px 1.6em 1.4em 0;
  padding: 1em 1em 1.2em 1.15em;
  border: 0;
  border-radius: 0;
  background: #1c0a07;
  font-size: 1em;
  opacity: 1;
}
#dashboard:before {
  content: "";
  display: block;
  position: absolute;
  left: 0;
  right: 0;
  top: auto;
  bottom: 100%;
  width: auto;
  height: 4.6vw;
  max-height: 19.5px;
  background: #5a3a2e;
  transform: skewX(-45deg);
  transform-origin: 0 100%;
}
#dashboard:after {
  content: "";
  display: block;
  position: absolute;
  top: 0;
  bottom: 0;
  left: 100%;
  right: auto;
  width: 4.6vw;
  max-width: 19.5px;
  height: auto;
  background: #0a0302;
  transform: skewY(-45deg);
  transform-origin: 0 0;
  visibility: visible;
}
#dashboard>ul {
  display: flex;
  flex-wrap: wrap;
  column-gap: 1.2em;
  float: none;
  margin: 0;
  padding: .55em 0;
  border: 0;
  text-align: left;
}
#dashboard ul+h4+ul {
  border-top: 2px solid #6a4a3c;
}
#dashboard li {
  display: block;
  flex: 1 1 93px;
  min-width: 0;
  position: relative;
  margin: 0;
  padding: 0;
}
#dashboard a,
#dashboard span {
  display: inline-block;
  width: auto;
  height: auto;
  margin: 0;
  padding: .24em 0 .3em;
  border: 0;
  background: none;
  font-family: Impact,Haettenschweiler,"DIN Condensed","Arial Narrow Bold",Anton,"Avenir Next Condensed","Roboto Condensed","sans-serif-condensed","Liberation Sans Narrow",sans-serif;
  font-weight: 700;
  font-synthesis: none;
  font-size: 1.22em;
  line-height: 1.24;
  text-align: left;
  color: #fff4da;
}
#dashboard a:hover {
  color: #ff8a66;
  background: none;
}
#dashboard .current {
  margin: .1em 0 .1em -.35em;
  padding: .16em .4em .24em;
  background: #f23f1e;
  color: #1c0a07;
}
#dashboard .secondary {
  left: 0;
  right: auto;
  top: 100%;
  min-width: 12em;
  padding: .5em 1em;
  background: #fff4da;
}
#dashboard .secondary:not(.hidden) {
  display: block;
}
#dashboard .secondary a {
  color: #1c0a07;
}
#dashboard .secondary a:hover {
  color: #a81f07;
}
.listbox,
fieldset fieldset.listbox {
  margin: 0;
  padding: 0;
  border: 0;
  background: none;
  box-shadow: none;
  overflow: visible;
}
#main .listbox {
  margin: 0 0 1.6em;
}
#main .listbox>.heading {
  display: block;
  margin: 1em 0 .45em;
  padding: 0;
  font-family: Impact,Haettenschweiler,"DIN Condensed","Arial Narrow Bold",Anton,"Avenir Next Condensed","Roboto Condensed","sans-serif-condensed","Liberation Sans Narrow",sans-serif;
  font-weight: 700;
  font-synthesis: none;
  font-size: 2.48em;
  line-height: 1.05;
  text-transform: uppercase;
  color: #fff4da;
}
#main .listbox>h5.heading {
  font-size: 1.74em;
}
#main .listbox>.heading a,
#main .listbox .heading a:visited {
  padding: 0;
  border: 0;
  color: #fff4da;
}
#main .listbox>.heading a:hover {
  background: none;
  color: #1c0a07;
}
#main .listbox>.heading.landmark {
  font-size: 0;
}
#main .listbox .index {
  margin: 0;
  padding: 0;
  background: none;
  box-shadow: none;
}
#main .listbox>.actions,
#main .listbox>p.actions {
  float: none;
  margin: .6em 0 0;
  padding: 0;
  text-align: left;
}
#main .listbox>.index>li:not(.blurb) {
  margin: .32em 0;
}
#main .listbox>.index>li>a:not(.tag) {
  font-weight: 700;
}
#main .listbox .commas li {
  display: inline;
}
#user-fandoms .index {
  display: flex;
  flex-wrap: wrap;
  column-gap: 2em;
}
#user-fandoms .index li {
  flex: 1 1 17em;
}
#main li.collection p.type {
  margin: 0 0 1em;
}
#main p.message.footnote {
  margin-bottom: 3.4em;
}
#main .home>.header {
  position: relative;
  min-height: 0;
  margin: 0;
  padding: 0;
}
#main .home>.header h2.heading {
  margin: .62em 0 .2em;
  padding: 0;
  border: 0;
  text-align: left;
  font-size: 10.6vmin;
}
#main .home>.primary:has(.icon img) {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  column-gap: 1.5rem;
  padding-top: .6rem;
}
#main .home>.primary:has(.icon img)>* {
  flex: 0 0 100%;
  min-width: 0;
}
#main .home>.primary:has(.icon img)>h2.heading {
  flex: 1 1 55%;
  margin: 0;
}
#main.dashboard>h2.heading {
  font-size: 10vmin;
}
#main .home>.primary .icon {
  position: static;
}
#main .home>.primary:has(.icon img)>.icon {
  order: -1;
  flex: none;
  width: auto;
  height: auto;
  margin: .5rem 0 .5rem .6rem;
}
#main .home.tag>.primary>.icon,
#main .news.home>.primary>.icon,
#main .admin.home>.primary>.icon {
  display: none;
}
#main .home>.primary .icon a {
  display: block;
  border: 0;
  background: none;
}
#main .home>.primary img.icon,
#main .home>.primary .icon img {
  position: static;
  display: block;
  width: 6rem;
  height: 6rem;
  max-width: 18vw;
  max-height: 18vw;
  box-shadow: 0 0 0 4.5px #1c0a07;
  transform: none;
}
#main .home>.primary p.icon img.icon {
  transform: none;
}
#main .home>.header .userstuff,
#main .home>.header dl.stats,
#main .home>.header .type {
  margin: .3em 0;
  text-align: left;
  font-weight: 700;
}
#main ul.media,
#main ol.alphabet {
  display: flex;
  flex-wrap: wrap;
  column-gap: 4%;
  background: none;
}
#main ul.media>li,
#main ol.alphabet>li {
  flex: 1 1 19em;
  float: none;
  width: auto;
  min-height: 0;
  margin: 0 0 1.2em;
  padding: 0;
}
#main .alphabet .listbox li,
.alphabet .listbox li {
  display: block;
  float: none;
  width: auto;
  margin: .32em 0;
}
#main ul.alphabet.actions {
  column-gap: .9em;
}
#main .alphabet .heading .top {
  float: right;
  margin: 0;
  padding: 0;
  background: none;
}
#main .alphabet .heading .top a {
  padding: 0;
  background: none;
  font-size: .7em;
  color: #1c0a07;
}
ul.cloud {
  margin: 1em 0 2em;
  line-height: 1.6;
  text-align: left;
}
a.cloud1 {
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif;
  font-weight: 700;
  font-size: .85em;
  color: #1c0a07;
  border: 0;
}
a.cloud2 {
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif;
  font-weight: 700;
  font-size: .95em;
  color: #1c0a07;
  border: 0;
}
a.cloud3 {
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif;
  font-weight: 700;
  font-size: 1.1em;
  color: #1c0a07;
  border: 0;
}
a.cloud4 {
  font-family: Impact,Haettenschweiler,"DIN Condensed","Arial Narrow Bold",Anton,"Avenir Next Condensed","Roboto Condensed","sans-serif-condensed","Liberation Sans Narrow",sans-serif;
  font-weight: 700;
  font-synthesis: none;
  font-size: 1.37em;
  color: #1c0a07;
  border: 0;
}
a.cloud5 {
  font-family: Impact,Haettenschweiler,"DIN Condensed","Arial Narrow Bold",Anton,"Avenir Next Condensed","Roboto Condensed","sans-serif-condensed","Liberation Sans Narrow",sans-serif;
  font-weight: 700;
  font-synthesis: none;
  font-size: 1.67em;
  color: #1c0a07;
  border: 0;
}
a.cloud6 {
  font-family: Impact,Haettenschweiler,"DIN Condensed","Arial Narrow Bold",Anton,"Avenir Next Condensed","Roboto Condensed","sans-serif-condensed","Liberation Sans Narrow",sans-serif;
  font-weight: 700;
  font-synthesis: none;
  font-size: 2.04em;
  color: #1c0a07;
  border: 0;
}
a.cloud7 {
  font-family: Impact,Haettenschweiler,"DIN Condensed","Arial Narrow Bold",Anton,"Avenir Next Condensed","Roboto Condensed","sans-serif-condensed","Liberation Sans Narrow",sans-serif;
  font-weight: 700;
  font-synthesis: none;
  font-size: 2.48em;
  color: #fff4da;
  border: 0;
}
a.cloud8 {
  font-family: Impact,Haettenschweiler,"DIN Condensed","Arial Narrow Bold",Anton,"Avenir Next Condensed","Roboto Condensed","sans-serif-condensed","Liberation Sans Narrow",sans-serif;
  font-weight: 700;
  font-synthesis: none;
  font-size: 3.07em;
  color: #fff4da;
  border: 0;
}
#main .statistics .index {
  margin-right: 4.6%;
}
#main .statistics .index li {
  padding: .8em 0;
  border-top: 2px solid #1c0a07;
}
#main .statistics .index li:nth-of-type(even) {
  background: none;
}
#main .statistics .index dl {
  margin: 0;
  padding: 0;
  border: 0;
}
#main .statistics .index dt {
  font-weight: 700;
}
#main .statistics .index dl.stats {
  display: flex;
  flex-wrap: wrap;
  margin: .2em 0 0;
  text-align: left;
  column-gap: .35em;
}
#main .statistics .index dl.stats dt {
  font-weight: 400;
}
#main .statistics .index dl.stats dd {
  padding-right: .9em;
  font-weight: 700;
}
#main .statistics .index dl.stats dd:before {
  content: none;
}
#stat_chart {
  margin: 1.6em 0;
  max-width: 100%;
  overflow-x: auto;
  background: #fff6e2;
}
#stat_chart svg rect[fill="#ffffff"] {
  fill: #fff6e2;
}
#stat_chart svg rect[fill="#cccccc"],
#stat_chart svg rect[fill="#ebebeb"] {
  fill: #e8cfa0;
}
#stat_chart svg rect[fill="#333333"] {
  fill: #1c0a07;
}
#stat_chart svg rect[fill="#993333"] {
  fill: #f23f1e;
}
#stat_chart svg rect[fill="#336699"] {
  fill: #1c0a07;
}
#stat_chart svg text {
  fill: #1c0a07;
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif;
}
.notice,
.comment_notice,
.kudos_notice,
ul.notes,
.caution,
.error,
.comment_error,
.kudos_error,
.alert.flash {
  clear: both;
  margin: 1em 0;
  padding: .8em 1.1em .9em;
  border: 0;
  border-radius: 0;
  background: #1c0a07;
  box-shadow: none;
  color: #fff4da;
  font-weight: 700;
}
.notice a,
.kudos_notice a,
.comment_notice a,
.flash a,
.error a,
.kudos_error a,
.comment_error a,
ul.notes a {
  color: #fff4da;
  border-bottom-color: #fff4da;
}
.notice a:hover,
.error a:hover,
.flash a:hover {
  background: #fff4da;
  color: #1c0a07;
}
.caution,
.caution.notice,
.alert.flash {
  background: #fff4da;
  color: #1c0a07;
  box-shadow: inset 7.5px 0 0 #1c0a07;
  padding-left: 1.8em;
}
.caution a,
.alert.flash a {
  color: #1c0a07;
  border-bottom-color: #1c0a07;
}
.error,
.comment_error,
.kudos_error,
.flash.error {
  background: #fff4da;
  color: #a81f07;
  box-shadow: inset 7.5px 0 0 #a81f07;
  padding-left: 1.8em;
}
.error a,
.flash.error a {
  color: #a81f07;
  border-bottom-color: #a81f07;
}
.error h4,
.error .heading,
.notice h4,
.notice .heading {
  color: inherit;
}
#main .error,
#main .caution,
#main .alert.flash {
  padding: .8em 1.1em .9em 1.8em;
}
#main .error h4 {
  margin-top: .2em;
}
.notice p {
  padding: .2em 0;
}
.required.notice {
  color: #fff4da;
}
#main ul.notes {
  padding-left: 2.4em;
}
#main .notice input[type="submit"] {
  background: #f23f1e;
  color: #1c0a07;
}
.annotation {
  margin: 1em 0;
  border: 0;
  background: #fae0b0;
}
.announcement .userstuff {
  margin: .8em 0;
  padding: .8em 3.4em .9em 1.2em;
  border: 0;
  background: #1c0a07;
  color: #fff4da;
  font-weight: 700;
}
.announcement .userstuff a {
  color: #fff4da;
  border-bottom-color: #fff4da;
}
.event .userstuff {
  background-image: none;
  background-color: #fff4da;
  color: #1c0a07;
}
.event .userstuff a {
  color: #1c0a07;
  border-bottom-color: #1c0a07;
}
.alert .userstuff {
  background-color: #fff4da;
  color: #a81f07;
}
.announcement p.submit {
  top: .55em;
  bottom: auto;
  right: .8em;
}
.announcement .action {
  padding: .05em .55em .15em;
  border: 0;
  border-radius: 0;
  background: #f23f1e;
  color: #1c0a07;
}
.announcement .thermometer .track {
  border: 0;
  background: #fff6e2;
}
#proxy-notice {
  padding: 0;
  border: 0;
  background: #fff4da;
  color: #1c0a07;
}
.required,
.important {
  color: #a81f07;
}
span.symbol,
span.question {
  display: inline-block;
  box-sizing: border-box;
  min-width: 1.4em;
  padding: 0;
  border: 0;
  border-radius: 0;
  background: #1c0a07;
  box-shadow: none;
  color: #fff4da;
  font-family: Impact,Haettenschweiler,"DIN Condensed","Arial Narrow Bold",Anton,"Avenir Next Condensed","Roboto Condensed","sans-serif-condensed","Liberation Sans Narrow",sans-serif;
  font-weight: 700;
  font-synthesis: none;
  font-size: .95em;
  line-height: 1.4;
  text-align: center;
  vertical-align: baseline;
}
span.symbol span {
  padding: 0;
}
form.filters span.question,
#add_comment span.question,
#bookmark-form span.question {
  background: #ff8a66;
  color: #1c0a07;
}
.question a:hover,
a.question:hover span.question {
  background: #a81f07;
  color: #fff;
}
.example,
.faq .example,
.guideline .example {
  margin: 1em 0;
  padding: .8em 1.1em;
  border: 0;
  background: #1c0a0712;
}
.faq .userstuff .notice,
.faq .userstuff .caution {
  margin: 1em 0;
}
table {
  width: 100%;
  background: #fff6e2;
}
thead,
tfoot {
  border: 0;
}
thead td,
thead th,
tfoot td {
  padding: .55em .8em;
  border: 0;
  background: #1c0a07;
  font-family: Impact,Haettenschweiler,"DIN Condensed","Arial Narrow Bold",Anton,"Avenir Next Condensed","Roboto Condensed","sans-serif-condensed","Liberation Sans Narrow",sans-serif;
  font-weight: 700;
  font-synthesis: none;
  font-size: 1.2em;
  color: #fff4da;
}
tbody tr {
  border-bottom: 2px solid #1c0a0733;
}
th,
tr:hover,
col.name {
  border: 0;
  background: none;
  padding: .5em .8em;
}
tbody tr:hover {
  background: #fae0b0;
}
td {
  padding: .5em .8em;
}
#main.system .userstuff,
#main .admin>.userstuff,
#main .news.module>.userstuff,
#main .bio .userstuff {
  position: relative;
  box-sizing: border-box;
  max-width: none;
  margin: 33px 4.6% 2em 0;
  padding: 1.6em 4.6% 1.8em;
  border: 0;
  background: #fff6e2;
}
#main.system .admin>.userstuff:before,
#main .news.module>.userstuff:before,
#main .bio .userstuff:before {
  content: "";
  display: block;
  position: absolute;
  left: 0;
  right: 0;
  top: auto;
  bottom: 100%;
  width: auto;
  height: 4.6vw;
  max-height: 19.5px;
  background: #fff;
  transform: skewX(-45deg);
  transform-origin: 0 100%;
}
#main.system .admin>.userstuff:after,
#main .news.module>.userstuff:after,
#main .bio .userstuff:after {
  content: "";
  display: block;
  position: absolute;
  top: 0;
  bottom: 0;
  left: 100%;
  right: auto;
  width: 4.6vw;
  max-width: 19.5px;
  height: auto;
  background: #e2ac68;
  transform: skewY(-45deg);
  transform-origin: 0 0;
  visibility: visible;
}
#main.system .userstuff .userstuff,
#main .splash .userstuff {
  margin: .4em 0;
  padding: 0;
  background: none;
}
#main .userstuff nav.toc {
  margin: 0 0 1.6em;
}
.faq .categories h3,
.tos .userstuff nav.toc>details>summary {
  border: 0;
}
#main .news.home .module.group>.header h3.heading {
  text-align: left;
  font-size: 2.48em;
}
#main .news.home .module.group>.header h3.heading a {
  border: 0;
  color: #fff4da;
}
#main .news.home .module.group>ul.actions {
  float: none;
  text-align: left;
}
.userstuff thead th,
.userstuff thead td {
  background: #1c0a07;
  color: #fff4da;
}
.news .meta dt,
.news .meta dd {
  display: inline;
}
#main .news .wrapper dl.meta {
  margin: 0;
  padding: .3em 0;
  background: none;
}
#main .news .wrapper dl.meta:before,
#main .news .wrapper dl.meta:after {
  content: none;
}
#main.errors h2,
#main.errors p,
#main.errors .heading {
  margin-right: 0;
}
#modal-bg {
  background: #1c0a07cc;
}
#modal {
  border: 0;
  border-radius: 0;
  background: #fff6e2;
  box-shadow: 0 0 0 4.5px #1c0a07;
  color: #1c0a07;
}
#modal .content {
  padding: 1.4em 1.6em;
  border: 0;
  font-size: 1em;
  line-height: 1.5;
}
#modal dl#symbols-key>dt {
  width: 36px;
}
#modal dl#symbols-key>dd {
  margin: -36px 0 1.5em 46.5px;
}
#modal #symbols-key h4 {
  margin: 0 0 .5em;
}
#modal #symbols-key dl {
  margin: 0;
  border: 0;
  padding: 0;
}
#modal .footer {
  height: 33px;
  background: #1c0a07;
  font-family: Impact,Haettenschweiler,"DIN Condensed","Arial Narrow Bold",Anton,"Avenir Next Condensed","Roboto Condensed","sans-serif-condensed","Liberation Sans Narrow",sans-serif;
  font-weight: 700;
  font-synthesis: none;
  font-size: 1.2em;
  color: #fff4da;
}
#modal .footer .action.modal-closer {
  bottom: 3.75px;
  margin: 0;
  padding: .2em .8em .28em;
  background: #f23f1e;
  color: #1c0a07;
}
.qtip-content {
  padding: .5em .8em;
  border: 0;
  background: #1c0a07;
  color: #fff4da;
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif;
  font-size: 12px;
}
#ui-datepicker-div {
  padding: .7em;
  border: 0;
  background: #fff4da;
  box-shadow: 0 0 0 3px #1c0a07;
  color: #1c0a07;
}
.ui-datepicker table {
  background: none;
}
.ui-datepicker td,
.ui-datepicker th {
  padding: .2em;
  border: 0;
  text-align: center;
}
.ui-datepicker tr:hover,
.ui-datepicker td:hover {
  background: none;
}
.ui-datepicker td a {
  display: block;
  padding: .25em 0;
  border: 0;
  background: #fae0b0;
  color: #1c0a07;
  font-weight: 700;
}
.ui-datepicker td a:hover,
.ui-datepicker td a.ui-state-active {
  background: #1c0a07;
  color: #fff4da;
}
#tos_prompt {
  background: #fff6e2;
  color: #1c0a07;
}
#tos_prompt .heading {
  padding: .4em 0 .5em;
  background: #1c0a07;
  font-family: Impact,Haettenschweiler,"DIN Condensed","Arial Narrow Bold",Anton,"Avenir Next Condensed","Roboto Condensed","sans-serif-condensed","Liberation Sans Narrow",sans-serif;
  font-weight: 700;
  font-synthesis: none;
  font-size: 1.89em;
  color: #fff4da;
}
#tos_prompt .submit button {
  padding: .4em 1em .5em;
}
#tos_prompt [disabled] {
  background: #d9b98a;
  color: #5a3a2e;
}
#main fieldset .heading,
#main fieldset .listbox>.heading,
#main fieldset .listbox>.heading a,
#main li.blurb .listbox>.heading,
#main li.blurb .listbox>.heading a {
  color: #1c0a07;
}
#main #feedback .toggled .heading {
  color: #fff4da;
}
#main fieldset>h3.heading {
  margin-top: .1em;
}
#main fieldset fieldset>h3.heading {
  font-size: 1.52em;
}
#main fieldset .listbox>h4.heading,
#main fieldset .listbox>h5.heading,
#main li.blurb .listbox>h5.heading {
  margin: .6em 0 .4em;
  font-size: 1.33em;
}
#main dd.listbox>h4.heading {
  display: none;
}
#main .listbox>.heading ul.actions {
  display: inline-flex;
  float: none;
  margin: 0 0 0 .7em;
  column-gap: .4em;
  vertical-align: .14em;
}
#main .listbox>.heading ul.actions a {
  padding: .3em .8em .38em;
  font-size: .8em;
  color: #fff4da;
  text-transform: none;
}
#main fieldset.listbox>.index {
  display: flex;
  flex-wrap: wrap;
  column-gap: 2em;
}
#main fieldset.listbox>.index li {
  display: flex;
  align-items: center;
  column-gap: .7em;
  flex: 1 1 17em;
  float: none;
  width: auto;
  min-width: 0;
  margin: .3em 0;
}
#main td {
  overflow-wrap: anywhere;
}
#main h2.heading+form>fieldset:first-child {
  margin-top: 46.5px;
}
#main dl.index {
  margin: 1em 4.6% 2.4em 0;
}
#main dl.index dt {
  margin: 0;
  padding: .8em 0 .3em;
  border: 0;
  border-top: 3px solid #1c0a07;
  background: none;
  font-size: 1.06em;
  font-weight: 700;
}
#main dl.index dd {
  margin: 0;
  padding: .2em 0 1.1em;
  border: 0;
  background: none;
}
#main dl.index li.warnings a.tag {
  color: #1c0a07;
  border-color: #1c0a07;
}
#main .actions label:has(select) {
  padding: 0;
  background: none;
}
#main .actions label:has(select):hover {
  transform: none;
  background: none;
}
#main .actions select {
  max-width: 100%;
}
#main li.blurb:not(:has(>dl.stats))>.header,
#main li.blurb:not(:has(>dl.stats))>ul.tags,
#main li.blurb:not(:has(>dl.stats))>blockquote {
  float: none;
  width: auto;
  max-width: 495px;
  margin-right: 0;
}
#main li.blurb h6.optional {
  display: block;
  margin: .8em 0 0;
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif;
  font-size: 1em;
  font-weight: 700;
}
#main .prompt.index>li.blurb>.header h4.heading {
  font-family: Impact,Haettenschweiler,"DIN Condensed","Arial Narrow Bold",Anton,"Avenir Next Condensed","Roboto Condensed","sans-serif-condensed","Liberation Sans Narrow",sans-serif;
  font-weight: 700;
  font-synthesis: none;
  font-size: 1.67em;
  line-height: 1.06;
  text-transform: uppercase;
}
#main li.blurb li.blurb {
  margin: .4em 0 0;
  padding: 1.2em 0 0;
  border-top: 3px solid #1c0a07;
  background: none;
  transform: none;
}
#main li.blurb li.blurb:before,
#main li.blurb li.blurb:after {
  content: none;
}
#main blockquote.blurb {
  margin: .6em 0 1em;
  padding: 1.1em 0 0;
  border: 0;
  border-top: 3px solid #1c0a07;
  background: none;
}
#main blockquote.blurb>* {
  font-size: 1em;
}
#main blockquote.blurb .datetime {
  position: static;
  margin: .5em 0;
}
#main blockquote.blurb dl.stats {
  display: flex;
  flex-wrap: wrap;
  float: none;
  margin: .6em 0 0;
  padding: 0;
  border: 0;
  text-align: left;
}
#main blockquote.blurb dl.stats dt,
#main blockquote.blurb dl.stats dd {
  float: none;
  width: auto;
  min-width: 0;
  margin: 0;
  padding: 0 .5em 0 0;
}
#main blockquote.blurb dl.stats dd {
  padding-right: 1.1em;
}
#main .splash .index:has(>li.comment) {
  padding-top: 19.5px;
}
.splash,
.logged-in .splash {
  display: block;
  max-width: none;
  margin: 0;
  padding: 0;
}
#main .splash>.module,
.logged-in .splash>.module,
.splash .browse,
.splash div.news,
.splash .intro,
.splash .social {
  float: none;
  clear: both;
  width: auto;
  margin: 0 0 2.6em;
  padding: 0;
}
#main .splash h3.heading {
  display: flex;
  flex-wrap: wrap;
  align-items: baseline;
  justify-content: space-between;
  column-gap: 1em;
  margin: .7em 0 .5em;
  padding: 0;
  border: 0;
  font-family: Impact,Haettenschweiler,"DIN Condensed","Arial Narrow Bold",Anton,"Avenir Next Condensed","Roboto Condensed","sans-serif-condensed","Liberation Sans Narrow",sans-serif;
  font-weight: 700;
  font-synthesis: none;
  font-size: 3.66em;
  line-height: 1;
  text-transform: uppercase;
  color: #fff4da;
}
.splash span.link {
  float: none;
}
.splash .link a {
  font-family: Impact,Haettenschweiler,"DIN Condensed","Arial Narrow Bold",Anton,"Avenir Next Condensed","Roboto Condensed","sans-serif-condensed","Liberation Sans Narrow",sans-serif;
  font-weight: 700;
  font-synthesis: none;
  font-size: .36em;
  text-transform: none;
  color: #1c0a07;
  border-bottom: 3px solid #1c0a07;
}
#main .splash .favorite>ul {
  display: flex;
  flex-wrap: wrap;
  column-gap: 1.4%;
  margin: 0;
  padding: 0;
}
#main .splash .favorite>ul>li {
  flex: 1 1 23.6%;
  min-width: 120px;
  max-width: 213px;
  margin: 0 0 1.1em;
  padding: 0;
}
.splash .favorite li a,
.splash .favorite li:nth-of-type(odd) a,
.splash .favorite li:nth-of-type(odd) a:hover {
  display: block;
  padding: 0;
  border: 0;
  background: none;
  font-family: Impact,Haettenschweiler,"DIN Condensed","Arial Narrow Bold",Anton,"Avenir Next Condensed","Roboto Condensed","sans-serif-condensed","Liberation Sans Narrow",sans-serif;
  font-weight: 700;
  font-synthesis: none;
  font-size: 1.28em;
  line-height: 1.14;
  color: #1c0a07;
  overflow-wrap: break-word;
}
.splash .favorite li a:before {
  content: "";
  display: block;
  width: 100%;
  margin: 0 0 .36em;
  aspect-ratio: 284/236;
  background-color: #1c0a07;
  background-repeat: no-repeat;
  transition: transform .3s ease;
}
.splash .favorite li a:hover,
.splash .favorite li:nth-of-type(odd) a:hover {
  color: #fff4da;
}
#main .splash .favorite>ul>li:last-child:nth-child(4n+1),
#main .splash .favorite>ul>li:last-child:nth-child(4n+2),
#main .splash .favorite>ul>li:last-child:nth-child(4n+3) {
  margin-right: auto;
}
#main .splash .browse>ul {
  display: flex;
  flex-wrap: wrap;
  float: none;
  column-gap: 4%;
  margin: 0;
  padding: 0;
}
.splash .browse li,
.splash .browse li:nth-of-type(1),
.splash .browse li:nth-of-type(2) {
  flex: 1 1 13em;
  float: none;
  width: auto;
  margin: 0;
  padding: .3em 0;
}
.splash .browse li a {
  display: inline-block;
  padding: 0;
  border: 0;
  font-family: Impact,Haettenschweiler,"DIN Condensed","Arial Narrow Bold",Anton,"Avenir Next Condensed","Roboto Condensed","sans-serif-condensed","Liberation Sans Narrow",sans-serif;
  font-weight: 700;
  font-synthesis: none;
  font-size: 1.55em;
  line-height: 1.15;
  color: #1c0a07;
}
.splash .browse li a:before {
  content: none;
}
.splash .browse li a:hover {
  background: none;
  color: #fff4da;
}
#main .splash .intro h2.heading {
  font-size: 2.11em;
  line-height: 1.08;
}
.splash .intro .stats,
.splash .parent {
  text-align: left;
  font-size: 1.12em;
  font-weight: 700;
}
#main .splash .module div.account {
  position: relative;
  margin: 3em 4.6% 0 0;
  padding: 1.6em 4.6% 1.8em;
  border: 0;
  border-radius: 0;
  background: #fae0b0;
}
#main .splash .module div.account:before {
  content: "";
  display: block;
  position: absolute;
  left: 0;
  right: 0;
  top: auto;
  bottom: 100%;
  width: auto;
  height: 4.6vw;
  max-height: 22.5px;
  background: #fff4da;
  transform: skewX(-45deg);
  transform-origin: 0 100%;
}
#main .splash .module div.account:after {
  content: "";
  display: block;
  position: absolute;
  top: 0;
  bottom: 0;
  left: 100%;
  right: auto;
  width: 4.6vw;
  max-width: 22.5px;
  height: auto;
  background: #cf8b45;
  transform: skewY(-45deg);
  transform-origin: 0 0;
  visibility: visible;
}
#main .splash .account .heading {
  margin: 0 0 .4em;
  font-size: 1.59em;
}
.splash .account p {
  margin: .7em 0;
}
.splash .account ul {
  margin: 0 0 0 1.3em;
}
#main .splash .account li {
  margin: .35em 0;
}
#main .splash .account p.actions {
  text-align: left;
}
.splash .news li,
.splash .news li:last-of-type {
  margin: 0;
  padding: 1.1em 0 1.2em;
  border: 0;
  border-top: 3px solid #1c0a07;
}
#main .splash .news .header {
  margin: 0;
  padding: 0;
}
#main .splash .news li h4.heading {
  margin: 0;
  font-size: 1.74em;
}
#main .splash .news li h4.heading a {
  border: 0;
}
.splash .news .meta {
  margin: .2em 0 .4em;
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif;
  font-size: .95em;
}
.splash .news blockquote {
  float: none;
  margin: .4em 0;
}
.splash .jump {
  margin: .4em 0 0;
  text-align: left;
  font-weight: 700;
}
.splash .social ul {
  display: flex;
  flex-wrap: wrap;
  column-gap: 1.4em;
}
.splash .social li {
  margin: .2em 0;
  font-family: Impact,Haettenschweiler,"DIN Condensed","Arial Narrow Bold",Anton,"Avenir Next Condensed","Roboto Condensed","sans-serif-condensed","Liberation Sans Narrow",sans-serif;
  font-weight: 700;
  font-synthesis: none;
  font-size: 1.44em;
}
#footer {
  position: relative;
  z-index: 2;
  float: none;
  clear: both;
  box-sizing: border-box;
  width: auto;
  margin: 13.7vw 0 0;
  padding: 7em 0 3em;
  border: 0;
  background: #1c0a07;
  font-size: .95em;
  color: #edcf9e;
}
#footer ul.navigation {
  display: flex;
  flex-wrap: wrap;
  justify-content: space-between;
  position: relative;
  float: none;
  width: 92.5%;
  max-width: 888px;
  margin: 0 auto;
  padding: 0;
}
#footer li.module {
  flex: 1 1 9.4em;
  max-width: 18em;
  margin: 0 1em 1.6em 0;
  padding: 0;
  font-size: 1em;
}
#footer h4.heading {
  margin: 0 0 .4em;
  font-family: Impact,Haettenschweiler,"DIN Condensed","Arial Narrow Bold",Anton,"Avenir Next Condensed","Roboto Condensed","sans-serif-condensed","Liberation Sans Narrow",sans-serif;
  font-weight: 700;
  font-synthesis: none;
  font-size: 1.44em;
  color: #fff4da;
}
#footer ul.menu li {
  margin: .4em 0;
}
#footer a,
#footer button {
  color: #edcf9e;
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif;
  font-size: 1em;
  font-weight: 400;
  line-height: 1.35;
  text-decoration: none;
  background: none;
}
#footer a:hover,
#footer button:hover,
#footer a:focus,
#footer button:focus {
  color: #fff4da;
  text-decoration: underline;
  background: none;
  transform: none;
}
#outer img[src*="lockblue"] {
  box-sizing: border-box;
  width: 0;
  height: 0;
  margin: 0 0 0 .4em;
  padding: .52em .42em;
  overflow: hidden;
  vertical-align: -.12em;
  background-image: linear-gradient(#1c0a07,#1c0a07),radial-gradient(circle at 50% 100%,#1c0a0700 .17em,#1c0a07 .19em .3em,#1c0a0700 .33em);
  background-size: 100% 56%,100% 46%;
  background-position: 0 100%,0 0;
  background-repeat: no-repeat;
}
#workskin h2.title img[src*="lockblue"] {
  display: block;
  margin: 0 0 .3em .05em;
  font-size: .42em;
}
#outer {
  background-color: var(--bg);
  background-image: url("https://i.imgur.com/JReFw7p.png"),radial-gradient(circle at 14% -4%,#ff9a6e66 0%,#ff9a6e00 56%),linear-gradient(122deg,#5a080000 48%,#5a080047 100%);
  background-attachment: scroll,fixed,fixed;
}
body {
  --ls: drop-shadow(0 -.015em 0 #ffe9c4) drop-shadow(.015em 0 0 #9c4f2e) drop-shadow(0 -.015em 0 #fbdfb3) drop-shadow(.015em 0 0 #85401f) drop-shadow(0 -.015em 0 #f3d2a0) drop-shadow(.015em 0 0 #6e3019) drop-shadow(.11em .13em .085em #4a0700a6);
  --lb: drop-shadow(0 -.011em 0 #ffe9c4) drop-shadow(.011em 0 0 #9c4f2e) drop-shadow(0 -.011em 0 #fde3b9) drop-shadow(.011em 0 0 #8f4528) drop-shadow(0 -.011em 0 #f9dbad) drop-shadow(.011em 0 0 #823c22) drop-shadow(0 -.011em 0 #f5d3a1) drop-shadow(.011em 0 0 #75341c) drop-shadow(0 -.011em 0 #f0cb96) drop-shadow(.011em 0 0 #692c17) drop-shadow(.12em .13em .08em #4a0700a6);
}
li.blurb,
#main dl.meta,
#main li.comment,
#loginform,
#main form:not(.filters):not(.inbox):not(.simple)>fieldset,
#main .splash .module div.account {
  border: 1px solid #0000;
  border-image: url("https://i.imgur.com/3LN7jzZ.png") 184 240 200 216 stretch;
  border-image-width: 69px 90px 75px 81px;
  border-image-outset: 26px 80px 50px 6px;
  background-color: #f7daa8;
  background-image: url("https://i.imgur.com/TCF4qQn.jpeg");
  background-repeat: repeat;
  background-origin: border-box;
  box-shadow: none;
}
#workskin,
#main.system .userstuff,
#main .admin>.userstuff,
#main .bio .userstuff {
  border: 1px solid #0000;
  border-image: url("https://i.imgur.com/H7Wrgbt.png") 184 240 200 216 stretch;
  border-image-width: 69px 90px 75px 81px;
  border-image-outset: 26px 80px 50px 6px;
  background-color: #fbecd2;
  background-image: url("https://i.imgur.com/Oek7Xje.jpeg");
  background-repeat: repeat-y;
  background-position: 50% 0;
}
#main form.filters,
#feedback #add_comment,
#feedback #bookmark-form,
li.blurb.mystery {
  border: 1px solid #0000;
  border-image: url("https://i.imgur.com/Q9VzzPR.png") 184 240 200 216 stretch;
  border-image-width: 69px 90px 75px 81px;
  border-image-outset: 26px 80px 50px 6px;
  background-color: #38241c;
  background-image: url("https://i.imgur.com/h99lxRy.jpeg");
}
li.own.blurb {
  border: 1px solid #0000;
  border-image: url("https://i.imgur.com/Q9VzzPR.png") 184 240 200 216 stretch;
  border-image-width: 69px 90px 75px 81px;
  border-image-outset: 26px 80px 50px 6px;
}
li.blurb:before,
li.blurb:after,
#main dl.meta:before,
#main dl.meta:after,
#workskin:before,
#workskin:after,
#main li.comment:after,
#main form.filters:before,
#main form.filters:after,
#feedback #add_comment:before,
#feedback #add_comment:after,
#feedback #bookmark-form:before,
#feedback #bookmark-form:after,
#loginform:before,
#loginform:after,
#main form:not(.filters):not(.inbox):not(.simple)>fieldset:before,
#main form:not(.filters):not(.inbox):not(.simple)>fieldset:after,
#main .splash .module div.account:before,
#main .splash .module div.account:after,
#main .bio .userstuff:before,
#main .bio .userstuff:after {
  content: none;
}
#main h2.heading,
#main h2.heading>a.tag:last-child,
#main h3.heading,
#main h3.heading>.title,
#main .listbox>.heading,
#kudos p.kudos:before,
#comments_placeholder:before {
  background: #f6d6a2 url("https://i.imgur.com/egqxqCo.jpeg") 0 0;
  background-size: 465px 232.5px;
  -webkit-background-clip: text;
  background-clip: text;
  -webkit-text-fill-color: #0000;
  color: #f6d6a2;
  text-shadow: none;
  filter: var(--ls);
}
#main h2.heading,
#main h2.heading>a.tag:last-child {
  background-size: 750px 375px;
  letter-spacing: .02em;
  line-height: 1.07;
  filter: var(--lb);
}
#main h2.heading a,
#main h3.heading a {
  text-shadow: none;
}
#main h2.heading:has(>a.tag:last-child),
#main h3.heading:has(>.title),
#main #workskin h2.heading,
#main #workskin h3.heading,
#main fieldset h2.heading,
#main fieldset h3.heading,
#main fieldset .listbox>.heading,
#main li.blurb .listbox>.heading {
  background: none;
  -webkit-background-clip: border-box;
  background-clip: border-box;
  -webkit-text-fill-color: currentcolor;
  text-shadow: none;
  filter: none;
}
#main .home>.header h2.heading {
  font-size: 9.6vmin;
}
#main h2.heading:has(>a.tag:last-child),
#main h3.heading:has(>.title) {
  color: #fff0d2;
  text-shadow: 1px 2px 2.25px #160603a6;
}
#main li.blurb .header h4.heading a:first-child,
#main li.blurb>dl.stats>dd.kudos,
#main .comment h4.byline a,
#main #workskin h2.title {
  color: #2a1108;
  text-shadow: 0 1px 0 #fff6dfb3;
}
#header h1.heading {
  height: 43vw;
  min-height: 160.5px;
  max-height: 324.5px;
  padding: 0;
}
#header h1.heading:before {
  content: "";
  position: absolute;
  z-index: 2;
  left: 50%;
  bottom: 0;
  width: 99.6vw;
  max-width: 751.5px;
  aspect-ratio: 1760/760;
  transform: translateX(-50%);
  background: url("https://i.imgur.com/qZ9p3ep.png") 50% 100% no-repeat;
  background-size: 100% 100%;
}
#header .primary:before {
  content: "";
  display: block;
  position: absolute;
  z-index: -1;
  left: -50vw;
  right: -50vw;
  bottom: 100%;
  height: 2.7vw;
  max-height: 27.75px;
  background: #ecd0a0 url("https://i.imgur.com/QAKaTlb.jpeg") 50% 0 repeat-x;
  background-size: 1012.5px 100%;
}
#header h1.heading a span,
#header h1.heading a:after {
  z-index: 1;
  padding-bottom: .24em;
  color: #240b05;
}
#header h1.heading a span {
  font-size: 15.6vw;
}
#header h1.heading a:after {
  font-size: 102.5px;
}
#header nav:last-of-type {
  z-index: 1;
  margin: 0;
  padding: .4em 0 .55em;
  background: none;
  transform: none;
}
#header nav:last-of-type:before {
  z-index: -1;
  left: -50vw;
  right: -50vw;
  top: 0;
  bottom: 0;
  height: auto;
  max-height: none;
  transform: none;
  background: #dcb57e url("https://i.imgur.com/8XSOHqp.jpeg") 50% 0 repeat;
  background-size: 1012.5px 64px;
  box-shadow: inset 0 -2.25px 3.75px #7a481f80;
}
#header nav:last-of-type:after {
  z-index: -2;
  left: -50vw;
  right: -50vw;
  top: 100%;
  bottom: auto;
  width: auto;
  max-width: none;
  height: 69px;
  transform: none;
  background: linear-gradient(#0b0302bf,#0b030266 38%,#0b030000);
}
#header .primary>li>a,
#header .primary .open>a,
#header .primary .dropdown:hover>a,
#header .primary .dropdown>a:focus {
  color: #2a1108;
  text-shadow: 0 1px 0 #fff3d6a6;
}
#header .primary>li>a:hover,
#header .primary .open>a,
#header .primary .dropdown:hover>a {
  background: #2c1a14 url("https://i.imgur.com/h99lxRy.jpeg");
  box-shadow: inset 0 2.25px 4.5px #000000b3,0 1px 0 #fff3d68c;
  color: #fff0d2;
  text-shadow: none;
}
#header .primary>li.search {
  margin: .15em 0;
  padding: .35em 1.1em;
  border-radius: 3px;
  background: #2c1a14 url("https://i.imgur.com/h99lxRy.jpeg");
  box-shadow: inset 0 3.75px 6.75px #000000cc,inset 0 -1px 0 #ffffff1f,0 1px 0 #fff3d6b3;
}
#header #search input.text {
  height: 2.3em;
  border-bottom: 2px solid #d9b98a;
}
#header .menu,
#small_login,
.secondary {
  background: #2c1a14 url("https://i.imgur.com/h99lxRy.jpeg");
  box-shadow: 10.5px 13.5px 16.5px #0b030299,inset 0 1px 0 #ffffff2e;
}
#header #greeting,
#header #login {
  right: 13.5px;
}
#header #greeting .user>li {
  margin: 0 0 7.5px 21px;
}
#header #greeting .user>li>a,
#header #login .user>a {
  padding: .32em .6em .34em;
  border: 1px solid #0000;
  border-image: url("https://i.imgur.com/WuqsPIU.png") 70 100 80 94 stretch;
  border-image-width: 16px 22px 18px 21px;
  border-image-outset: 6px 19px 12px 2px;
  background: #f0cf9c url("https://i.imgur.com/TCF4qQn.jpeg");
  color: #2a1108;
  text-shadow: 0 1px 0 #fff3d6a6;
}
#header #greeting .user>li>a:hover,
#header #greeting .user>li>a:focus,
#header #greeting .user>li.open>a,
#header #login .user>a:hover {
  border-image: url("https://i.imgur.com/ZOThjqq.png") 70 100 80 94 stretch;
  border-image-width: 16px 22px 18px 21px;
  border-image-outset: 6px 19px 12px 2px;
  background: #d63a1c url("https://i.imgur.com/M84iUYD.jpeg");
  color: #fff0d2;
  text-shadow: 0 -1px 0 #7a1504;
}
#inner:before,
#inner:after {
  content: "";
  position: absolute;
  z-index: -1;
  top: 112.5px;
  width: 306px;
  height: 1944px;
  background: url("https://i.imgur.com/qv1TSQl.png") 0 0 no-repeat;
  background-size: 306px 1944px;
}
#inner:before {
  left: 50%;
  margin-left: -646.5px;
}
#inner:after {
  left: 50%;
  margin-left: 417px;
  background-image: url("https://i.imgur.com/qc1A5SS.png");
}
.actions a,
.actions a:link,
.action,
.action:link,
.actions button,
.actions input[type="submit"],
input[type="submit"],
button,
.actions label,
label.action {
  margin: .5em 1em .75em 0;
  border: 1px solid #0000;
  border-image: url("https://i.imgur.com/LBXaXJg.png") 70 100 80 94 stretch;
  border-image-width: 26px 38px 30px 35px;
  border-image-outset: 10px 32px 20px 4px;
  background: #38241c url("https://i.imgur.com/h99lxRy.jpeg");
  color: #fff0d2;
  text-shadow: 0 -1px 0 #000;
}
.actions a:hover,
.actions button:hover,
.actions input:hover,
.actions a:focus,
.actions button:focus,
.actions input:focus,
label.action:hover,
.action:hover,
.action:focus,
input[type="submit"]:hover {
  border: 1px solid #0000;
  background: #38241c url("https://i.imgur.com/h99lxRy.jpeg");
  color: #ff9c78;
  transform: translate(2.25px,-2.25px);
}
#main ol.year.actions>li>span.current,
#main>ul.actions>li>span.current,
#main .header>ul.actions>li>span.current {
  border: 1px solid #0000;
  border-image: url("https://i.imgur.com/LBXaXJg.png") 70 100 80 94 stretch;
  border-image-width: 26px 38px 30px 35px;
  border-image-outset: 10px 32px 20px 4px;
  background: #38241c url("https://i.imgur.com/h99lxRy.jpeg");
  color: #fff0d2;
}
#main>.navigation>ul.actions>li>a,
#main>ul.actions>li>a,
#main div.work:not(.listbox)>ul.actions>li>a,
#main .listbox>ul.actions>li>a,
#feedback>ul.actions>li>a,
#main .header>ul.actions>li>a,
#main>.home>ul.actions>li>a,
#main .splash .link a {
  border-image: none;
  text-shadow: none;
}
#main .comment ul.actions a,
#main .comment ul.actions label {
  border-image: none;
  text-shadow: none;
}
#main ol.index:has(>.blurb),
#main ul.index:has(>.blurb) {
  padding-top: 63px;
}
li.blurb,
.blurb .blurb {
  margin: 0 7.2% 7.4em 0;
  padding: 1.7em 4.2% 1.3em;
}
li.blurb:nth-child(3n+2) {
  background-image: url("https://i.imgur.com/1ZrSlHK.jpeg");
  background-position: 0 -67.5px;
}
li.blurb:nth-child(3n) {
  background-image: url("https://i.imgur.com/hT5828s.jpeg");
  background-position: -90px 0;
}
li.blurb:hover,
li.blurb:focus-within {
  transform: none;
}
#main ul.required-tags {
  position: absolute;
  z-index: 2;
  left: 2.6%;
  top: -61.5px;
  flex-wrap: nowrap;
  margin: 0;
}
#main ul.required-tags li {
  width: 49px;
  height: 58.5px;
  margin: 0;
}
#main ul.required-tags li>a>span,
#main ul.required-tags li>a:hover>span,
#main ul.required-tags li>a>span.rating,
#main ul.required-tags li>a>span.rating-explicit,
#main ul.required-tags li>a>span.warning-yes {
  width: 112.5px;
  height: 64.5px;
  margin: 0 0 0 -7.5px;
  padding: 0;
  overflow: hidden;
  box-shadow: none;
  background-color: #0000;
  background-repeat: no-repeat;
  background-size: 112.5px 64.5px;
  background-position: 0 0;
  transition: transform .15s ease;
}
#main ul.required-tags li>a:hover>span {
  transform: translate(-2.25px,2.25px);
}
#main ul.required-tags span:after {
  content: none;
}
#main ul.required-tags span.text,
#main ul.required-tags .rating .text,
#main ul.required-tags .warnings .text {
  display: block;
  padding-top: 82.5px;
  font-size: 1em;
}
#main ul.required-tags li>a>span.rating-general-audience,
#main ul.required-tags li>a:hover>span.rating-general-audience {
  background-image: url("https://i.imgur.com/zFlySOn.png");
}
#main ul.required-tags li>a>span.rating-teen,
#main ul.required-tags li>a:hover>span.rating-teen {
  background-image: url("https://i.imgur.com/RB59acn.png");
}
#main ul.required-tags li>a>span.rating-mature,
#main ul.required-tags li>a:hover>span.rating-mature {
  background-image: url("https://i.imgur.com/66ink9N.png");
}
#main ul.required-tags li>a>span.rating-explicit,
#main ul.required-tags li>a:hover>span.rating-explicit {
  background-image: url("https://i.imgur.com/aDu2Axl.png");
}
#main ul.required-tags li>a>span.rating-notrated,
#main ul.required-tags li>a:hover>span.rating-notrated {
  background-image: url("https://i.imgur.com/K6I5a7h.png");
}
#main ul.required-tags li>a>span.warning-no,
#main ul.required-tags li>a:hover>span.warning-no {
  background-image: url("https://i.imgur.com/gf3JLWD.png");
}
#main ul.required-tags li>a>span.warning-choosenotto,
#main ul.required-tags li>a:hover>span.warning-choosenotto {
  background-image: url("https://i.imgur.com/dtKhTTG.png");
}
#main ul.required-tags li>a>span.warning-yes,
#main ul.required-tags li>a:hover>span.warning-yes {
  background-image: url("https://i.imgur.com/yuivznc.png");
}
#main ul.required-tags li>a>span.category-gen,
#main ul.required-tags li>a:hover>span.category-gen {
  background-image: url("https://i.imgur.com/ctfA9fv.png");
}
#main ul.required-tags li>a>span.category-femslash,
#main ul.required-tags li>a:hover>span.category-femslash {
  background-image: url("https://i.imgur.com/ZzOJnRW.png");
}
#main ul.required-tags li>a>span.category-het,
#main ul.required-tags li>a:hover>span.category-het {
  background-image: url("https://i.imgur.com/3nBdjDi.png");
}
#main ul.required-tags li>a>span.category-slash,
#main ul.required-tags li>a:hover>span.category-slash {
  background-image: url("https://i.imgur.com/V0wRzBc.png");
}
#main ul.required-tags li>a>span.category-multi,
#main ul.required-tags li>a:hover>span.category-multi {
  background-image: url("https://i.imgur.com/UJjB9SZ.png");
}
#main ul.required-tags li>a>span.category-other,
#main ul.required-tags li>a:hover>span.category-other {
  background-image: url("https://i.imgur.com/NGtEExT.png");
}
#main ul.required-tags li>a>span.category-none,
#main ul.required-tags li>a:hover>span.category-none {
  background-image: url("https://i.imgur.com/kpehAEp.png");
}
#main ul.required-tags li>a>span.complete-yes,
#main ul.required-tags li>a:hover>span.complete-yes {
  background-image: url("https://i.imgur.com/gr3IMMi.png");
}
#main ul.required-tags li>a>span.complete-no,
#main ul.required-tags li>a:hover>span.complete-no {
  background-image: url("https://i.imgur.com/gvdQCGS.png");
}
#main ul.required-tags li>a>span.unknown,
#main ul.required-tags li>a:hover>span.unknown {
  background-image: url("https://i.imgur.com/R0YkqEu.png");
}
#outer img[src*="lockblue"] {
  width: 0;
  height: 0;
  margin: 0 0 0 .3em;
  padding: 10.5px 9.38px;
  background: url("https://i.imgur.com/jGxdsrT.png") 50% 50% no-repeat;
  background-size: 18.75px 21px;
  vertical-align: -.35em;
}
#outer #main li.blurb h4.heading img[src*="lockblue"],
#outer #workskin h2.title img[src*="lockblue"] {
  position: absolute;
  z-index: 3;
  left: 83%;
  top: -76px;
  margin: 0;
  padding: 45px 49px;
  background-image: url("https://i.imgur.com/DhfGeX5.png");
  background-size: 97.5px 90px;
}
li.draft.blurb,
li.blurb:has(>.header>.required-tags):has(>.caution) {
  outline: 2px dashed #5a3a2e;
  outline-offset: -8.25px;
}
#main form.filters {
  margin-top: 63px;
  margin-right: 5.5%;
}
#main form.filters dt.filter-toggle {
  border-top: 1px solid #0a0403;
  box-shadow: 0 -1px 0 #ffffff24;
}
#main form.filters .expander,
#main form.filters .expander:hover {
  border-image: none;
  background: none;
  transform: none;
}
#main form.filters .indicator {
  width: 31.5px;
  height: 21px;
  margin: -.2em .6em 0 0;
  background: url("https://i.imgur.com/YhWEfVB.png") 0 0 no-repeat;
  background-size: 31.5px 21px;
}
#main form.filters li label {
  align-items: center;
}
#main form.filters li {
  margin: .3em 0;
}
#main form.filters input:checked+.indicator {
  background: url("https://i.imgur.com/r2PFSzQ.png") 0 0 no-repeat;
  background-size: 31.5px 21px;
  box-shadow: none;
  transform: none;
}
#main form.filters dd.exclude input:checked+.indicator {
  background: url("https://i.imgur.com/y0K9bzm.png") 0 0 no-repeat;
  background-size: 31.5px 21px;
  box-shadow: none;
}
#main form.filters select,
#main form.filters input[type="text"] {
  background: #f4d6a4 url("https://i.imgur.com/1ZrSlHK.jpeg");
  box-shadow: inset 0 2.25px 4.5px #5a2c0c99,0 1px 0 #ffffff2e;
}
#main form.filters dd.submit input,
#main form.filters dd.submit input:hover {
  margin: .2em 0 1em;
  border-image: url("https://i.imgur.com/ZOThjqq.png") 70 100 80 94 stretch;
  border-image-width: 26px 38px 30px 35px;
  border-image-outset: 10px 32px 20px 4px;
  background: #d63a1c url("https://i.imgur.com/M84iUYD.jpeg");
  color: #fff0d2;
  text-shadow: 0 -1px 0 #7a1504;
}
#main form.filters dd.submit input:hover {
  transform: translate(2.25px,-2.25px);
}
#main form.filters legend {
  margin: 0 0 .35em;
}
#main form.filters legend:after {
  text-shadow: 0 -1px 0 #000;
}
#main.filtered li.blurb>.header,
#main.filtered li.blurb>ul.tags,
#main.filtered li.blurb>blockquote {
  width: 339px;
  margin-right: 18px;
}
#main form:not(.filters):not(.inbox):not(.simple)>fieldset {
  margin: 40.5px 7.2% 5.4em 0;
}
input,
textarea,
select,
input[type="text"],
input[type="search"],
input[type="email"],
input[type="url"],
input[type="number"] {
  border: 1px solid #a8733c;
  background-color: #fffaf0;
  box-shadow: inset 0 2.25px 5.25px #6b3d1c80,0 1px 0 #fff6dfb3;
}
#workskin {
  margin-top: 55.5px;
  margin-right: 7.2%;
  padding: 3.4em 9.5% 4.6em;
  background-image: url("https://i.imgur.com/Oek7Xje.jpeg");
  background-size: 1050px 1350px;
  background-position: 50% 0;
  background-repeat: repeat;
}
#main #chapters h3.title {
  border: 1px solid #0000;
  border-image: url("https://i.imgur.com/LBXaXJg.png") 70 100 80 94 stretch;
  border-image-width: 26px 38px 30px 35px;
  border-image-outset: 10px 32px 20px 4px;
  background: #38241c url("https://i.imgur.com/h99lxRy.jpeg");
  color: #ffe6c2;
  text-shadow: 0 -1px 0 #000;
}
#main #chapters h3.title:before,
#main #chapters h3.title:after {
  content: none;
}
#chapters>.userstuff>p:first-of-type:first-letter,
#chapters .chapter>.userstuff>p:first-of-type:first-letter {
  margin: .02em .1em 0 -.06em;
  padding: .24em .42em .30em .24em;
  background: url("https://i.imgur.com/Jp8qHD9.png") 0 0 no-repeat;
  background-size: 100% 100%;
  font-size: 4.03em;
  line-height: .86;
  color: #2a1108;
}
#chapters>.userstuff,
#chapters .chapter>.userstuff {
  overflow: visible;
}
.userstuff hr,
#workskin .userstuff hr {
  width: 435px;
  max-width: 100%;
  aspect-ratio: 580/168;
  margin: 1.4em auto 2.4em;
  background: url("https://i.imgur.com/YR7Fa8d.png") 50% 50% no-repeat;
  background-size: 100% 100%;
}
#chapters .userstuff blockquote {
  border: 1px solid #0000;
  border-image: url("https://i.imgur.com/ZOThjqq.png") 70 100 80 94 stretch;
  border-image-width: 26px 38px 30px 35px;
  border-image-outset: 10px 32px 20px 4px;
  background: #d63a1c url("https://i.imgur.com/M84iUYD.jpeg");
  color: #fff3dc;
  text-shadow: 0 -1px 0 #7a1504;
}
#main .afterword {
  position: relative;
}
#workskin .afterword:after {
  content: "";
  display: block;
  clear: both;
  width: 315px;
  max-width: 78%;
  aspect-ratio: 700/420;
  margin: 1.4em 0 -2.6em auto;
  background: url("https://i.imgur.com/902ON9k.png") 50% 50% no-repeat;
  background-size: 100% 100%;
}
#main dl.work.meta {
  display: flex;
  flex-wrap: wrap;
  margin: 42px 7.2% 5.4em 0;
  padding: 0;
  background-color: #6b4021;
  background-image: none;
  transform: none;
}
#main dl.work.meta>dt,
#main dl.work.meta>dd {
  float: none;
  box-sizing: border-box;
  margin: 0;
  padding: .62em .85em .66em;
  background-color: #f4d6a4;
  background-repeat: repeat;
  box-shadow: inset 0 2px 1px #fff4d8bf,inset 0 -2.25px 2.25px #a86a3080,inset 1px 0 0 #fff4d880,inset -2px 0 2px #a86a3066;
}
#main dl.work.meta>dt {
  flex: 0 0 23%;
  min-width: 96px;
  border-right: 2px solid #4a2811;
  border-bottom: 2px solid #4a2811;
  background-image: url("https://i.imgur.com/DEgcoN0.jpeg");
  color: #2a1108;
  text-shadow: 0 1px 0 #fff3d68c;
}
#main dl.work.meta>dd {
  flex: 1 1 60%;
  min-width: 0;
  border-bottom: 2px solid #4a2811;
  background-image: url("https://i.imgur.com/TCF4qQn.jpeg");
}
#main dl.work.meta>dd:nth-of-type(3n+2) {
  background-image: url("https://i.imgur.com/1ZrSlHK.jpeg");
}
#main dl.work.meta>dd:nth-of-type(3n) {
  background-image: url("https://i.imgur.com/hT5828s.jpeg");
}
#main .comment div.icon,
#main .home>.primary:has(.icon img)>.icon,
#main li.picture .header>.icon {
  box-shadow: none;
}
#main .comment div.icon {
  left: 28.5px;
  top: 28.5px;
  width: 17vw;
  max-width: 63px;
  height: auto;
  aspect-ratio: 1/1;
}
#main .comment div.icon a,
#main .comment div.icon img.icon,
#main .comment div.icon>span.icon {
  width: 100%;
  height: 100%;
  box-shadow: none;
}
#main .comment div.icon:after {
  content: "";
  position: absolute;
  left: -25%;
  top: -27.4%;
  width: 159.5%;
  height: 159.5%;
  background: url("https://i.imgur.com/Gy6yGyN.png") 0 0 no-repeat;
  background-size: 100% 100%;
}
#main li.comment {
  margin: 33px 7.2% 5.2em 0;
  padding: 1.8em 4.2% 1.7em 18px;
  min-height: 112.5px;
  box-sizing: border-box;
}
#main li.comment:before {
  content: "";
  display: block;
  position: static;
  float: left;
  left: auto;
  right: auto;
  width: 31vw;
  max-width: 106.5px;
  height: 26vw;
  max-height: 91.5px;
  background: none;
  transform: none;
}
#main li.comment.unreviewed:before,
#main li.comment.unread:before {
  background: none;
}
#main li.comment.unreviewed {
  border-image: url("https://i.imgur.com/Q9VzzPR.png") 184 240 200 216 stretch;
  border-image-width: 69px 90px 75px 81px;
  border-image-outset: 26px 80px 50px 6px;
}
#main li.comment.even {
  background-image: url("https://i.imgur.com/hT5828s.jpeg");
}
#main li.comment:hover,
#main li.comment:focus-within {
  transform: none;
}
#main .home>.primary:has(.icon img)>.icon {
  position: relative;
  margin: 2.8rem 3.1rem 3.4rem 2.3rem;
}
#main .home>.primary img.icon,
#main .home>.primary .icon img {
  width: 27vw;
  height: 27vw;
  max-width: 112.5px;
  max-height: 112.5px;
  box-shadow: none;
}
#main .home>.primary .icon:after {
  content: "";
  position: absolute;
  left: -24.7%;
  top: -28%;
  width: 160%;
  height: 160%;
  background: url("https://i.imgur.com/Gy6yGyN.png") 0 0 no-repeat;
  background-size: 100% 100%;
}
#header #greeting p.icon {
  position: relative;
}
#header #greeting img.icon {
  width: 30px;
  height: 30px;
  box-shadow: none;
}
#header #greeting p.icon:after {
  content: "";
  position: absolute;
  left: -7.5px;
  top: -8.25px;
  width: 48px;
  height: 48px;
  background: url("https://i.imgur.com/Gy6yGyN.png") 0 0 no-repeat;
  background-size: 48px 48px;
}
.notice,
.comment_notice,
.kudos_notice,
ul.notes,
.caution,
.error,
.comment_error,
.kudos_error,
.alert.flash,
.flash.notice {
  box-sizing: border-box;
  min-height: 63px;
  margin: 1.4em 7.2% 2em 0;
  border: 1px solid #0000;
  border-image: url("https://i.imgur.com/WuqsPIU.png") 70 100 80 94 stretch;
  border-image-width: 26px 38px 30px 35px;
  border-image-outset: 10px 32px 20px 4px;
  background: #f4d6a4 url("https://i.imgur.com/1ZrSlHK.jpeg");
  background-size: 1050px 675px;
  box-shadow: none;
  color: #2a1108;
}
.notice,
.comment_notice,
.kudos_notice,
.caution,
.error,
.comment_error,
.kudos_error,
.flash.notice,
.flash.error,
#main .error,
#main .caution,
#main .notice,
#main .alert.flash {
  padding: 1.9em 1.4em 1.15em 1.5em;
}
.notice:before,
.comment_notice:before,
.kudos_notice:before,
.caution:before,
.error:before,
.comment_error:before,
.kudos_error:before,
.alert.flash:before,
.flash.notice:before {
  content: "";
  display: block;
  position: static;
  float: left;
  box-sizing: border-box;
  width: 36%;
  max-width: 106.5px;
  height: auto;
  max-height: none;
  aspect-ratio: 2/1;
  margin: -16.5px 15px -1.1% -10.5px;
  border: 0;
  background: url("https://i.imgur.com/sXYBDZ2.png") 0 0 no-repeat;
  background-size: 100% 100%;
  transform: none;
}
.notice:after,
.comment_notice:after,
.kudos_notice:after,
.caution:after,
.error:after,
.comment_error:after,
.kudos_error:after,
.alert.flash:after,
.flash.notice:after {
  content: "";
  display: block;
  position: static;
  clear: both;
  width: auto;
  height: 0;
  border: 0;
  background: none;
  transform: none;
}
.caution,
.caution.notice,
.alert.flash {
  background: #f4d6a4 url("https://i.imgur.com/hT5828s.jpeg");
  background-size: 1050px 675px;
  box-shadow: none;
  transform: rotate(.55deg) rotateY(.02deg);
}
.caution:before,
.caution.notice:before,
.alert.flash:before {
  background-image: url("https://i.imgur.com/JcSfXx0.png");
}
.error,
.comment_error,
.kudos_error,
.flash.error {
  border-image: url("https://i.imgur.com/ZOThjqq.png") 70 100 80 94 stretch;
  border-image-width: 26px 38px 30px 35px;
  border-image-outset: 10px 32px 20px 4px;
  background: #d63a1c url("https://i.imgur.com/M84iUYD.jpeg");
  background-size: 750px 450px;
  box-shadow: none;
  transform: rotate(-1.5deg) rotateY(.02deg);
  color: #fff3dc;
  text-shadow: 0 -1px 0 #7a1504;
}
.error:before,
.comment_error:before,
.kudos_error:before,
.flash.error:before {
  background-image: url("https://i.imgur.com/iKQGj91.png");
}
.notice a,
.kudos_notice a,
.comment_notice a,
.flash a,
ul.notes a {
  color: #a81f07;
  border-bottom-color: #a81f07;
}
.error a,
.flash.error a {
  color: #fff3dc;
  border-bottom-color: #fff3dc;
}
#dashboard,
#dashboard.own {
  position: relative;
  z-index: 1;
  margin: 75px 5.4em 5em 0;
  padding: 0;
  border: 1px solid #0000;
  border-image: url("https://i.imgur.com/CKDDyR4.png") 184 240 200 216 stretch;
  border-image-width: 69px 90px 75px 81px;
  border-image-outset: 39px 93px 36px 6px;
  background: none;
}
#dashboard:before {
  content: "";
  display: block;
  position: absolute;
  z-index: -1;
  left: 0;
  right: 0;
  top: auto;
  bottom: 100%;
  width: auto;
  max-width: none;
  height: 36px;
  max-height: none;
  background: #fbe2b4 url("https://i.imgur.com/vR8tujd.jpeg") 0 0 no-repeat;
  background-size: 100% 100%;
  box-shadow: none;
  transform: skewX(-45deg);
  transform-origin: 0 100%;
}
#dashboard:after {
  content: none;
}
#dashboard>ul,
#dashboard ul+h4+ul {
  display: flex;
  flex-wrap: wrap;
  column-gap: 0;
  margin: 0;
  padding: 0;
  border: 0;
}
#dashboard>ul>li {
  position: relative;
  left: 0;
  flex: 1 1 auto;
  min-width: 93px;
  box-sizing: border-box;
  height: 28.5px;
  margin: 0;
  background: #f4d6a4 url("https://i.imgur.com/olWmUpb.jpeg") 0 0 no-repeat;
  background-size: 100% 100%;
}
#dashboard>ul>li:nth-child(3n+2) {
  background-image: url("https://i.imgur.com/piXVGti.jpeg");
}
#dashboard>ul>li:nth-child(3n) {
  background-image: url("https://i.imgur.com/EUjnAUS.jpeg");
}
#dashboard>ul>li:after {
  content: "";
  display: block;
  position: absolute;
  z-index: -2;
  left: 100%;
  top: -36px;
  width: 36px;
  height: 64.5px;
  background: url("https://i.imgur.com/El3VmDs.png") 0 0 no-repeat;
  background-size: 36px 64.5px;
}
#dashboard>ul>li:nth-child(even):after {
  background-image: url("https://i.imgur.com/QokxDV2.png");
}
#dashboard>ul:before,
#dashboard ul+h4+ul:before {
  content: "";
  display: block;
  z-index: -1;
  flex: 1 0 100%;
  box-sizing: border-box;
  height: 64.5px;
  margin: -36px -36px 0 0;
  border: 0 solid #0000;
  border-right-width: 36px;
  background: url("https://i.imgur.com/TSVgrwj.png") 100% 0 no-repeat border-box,url("https://i.imgur.com/sQ6oJKQ.jpeg") 0 100% no-repeat padding-box;
  background-size: 36px 64.5px,100% 28.5px;
}
#dashboard h4+ul+h4+ul:before {
  background: url("https://i.imgur.com/TSVgrwj.png") 100% 0 no-repeat border-box,url("https://i.imgur.com/jMSqiJo.jpeg") 0 100% no-repeat padding-box;
  background-size: 36px 64.5px,100% 28.5px;
}
#dashboard>ul>li>a,
#dashboard>ul>li>span {
  display: block;
  overflow: hidden;
  height: 28.5px;
  box-sizing: border-box;
  padding: 0 .25em 0 .8em;
  font-size: 1.02em;
  line-height: 28.5px;
  white-space: nowrap;
  text-overflow: ellipsis;
  color: #2a1108;
  text-shadow: 0 1px 0 #fff3d6b3;
  transition: transform .16s ease;
}
#dashboard a:hover {
  color: #a81f07;
}
#dashboard>ul>li:has(>.current) {
  z-index: 1;
  left: 0;
  flex-basis: 100%;
  background: none;
}
#dashboard>ul>li:has(>.current):after {
  z-index: 0;
  left: 0;
  right: -36px;
  top: -37.5px;
  width: auto;
  height: 66px;
  border: 0 solid #0000;
  border-image: url("https://i.imgur.com/3WjOJ5r.png") 0 192 0 96 fill stretch;
  border-image-width: 0 72px 0 36px;
  background: none;
}
#dashboard>ul>li>.current {
  position: relative;
  z-index: 1;
  margin: 0 0 0 19.5px;
  padding: 0 .25em 0 .8em;
  border: 0;
  background: none;
  transform: none;
  color: #fff0d2;
  text-shadow: 0 -1px 0 #7a1504;
}
#main dl.statistics.meta {
  position: relative;
  display: block;
  width: 156%;
  max-width: 517.5px;
  aspect-ratio: 1160/1040;
  margin: -2.6em 0 1.4em -19.5px;
  padding: 0;
  border-image: none;
  background: url("https://i.imgur.com/bPVUYVA.png") 0 0 no-repeat;
  background-size: 100% 100%;
}
#main dl.statistics.meta dt,
#main dl.statistics.meta dd {
  position: absolute;
  float: none;
  clear: none;
  box-sizing: border-box;
  width: 21.5%;
  margin: 0;
  padding: 0 0 0 1.7%;
  text-align: left;
  color: #2a1108;
  text-shadow: 0 1px 0 #fff3d6b3;
}
#main dl.statistics.meta dt {
  margin-top: 1.3%;
  font-family: Impact,Haettenschweiler,"DIN Condensed","Arial Narrow Bold",Anton,"Avenir Next Condensed","Roboto Condensed","sans-serif-condensed","Liberation Sans Narrow",sans-serif;
  font-weight: 400;
  font-synthesis: none;
  font-size: .82em;
  line-height: 1.25;
  white-space: nowrap;
}
#main dl.statistics.meta dd {
  margin-top: 4.1%;
  font-family: Impact,Haettenschweiler,"DIN Condensed","Arial Narrow Bold",Anton,"Avenir Next Condensed","Roboto Condensed","sans-serif-condensed","Liberation Sans Narrow",sans-serif;
  font-weight: 700;
  font-synthesis: none;
  font-size: 1.93em;
  line-height: 1.1;
}
#main dl.statistics.meta .hits {
  left: 4.3%;
  top: 33.2%;
  width: 62%;
}
#main dl.statistics.meta .kudos {
  left: 4.3%;
  top: 47.6%;
}
#main dl.statistics.meta .comment_thread_count {
  left: 26%;
  top: 47.6%;
}
#main dl.statistics.meta .bookmarks {
  left: 47.6%;
  top: 47.6%;
}
#main dl.statistics.meta .words {
  left: 4.3%;
  top: 62%;
  width: 62%;
}
#main dl.statistics.meta .user_subscriptions {
  left: 4.3%;
  top: 76.5%;
}
#main dl.statistics.meta .subscriptions {
  left: 47.4%;
  top: 76.5%;
}
#main ul.statistics.index {
  margin: 0;
}
#main ul.statistics.index>li.fandom {
  position: relative;
  z-index: 0;
  display: block;
  margin: 123px 7.2% 4.6em 0;
  padding: 0;
  border: 1px solid #0000;
  border-image: url("https://i.imgur.com/CKDDyR4.png") 184 240 200 216 stretch;
  border-image-width: 69px 90px 75px 81px;
  border-image-outset: 26px 80px 50px 6px;
}
#main ul.statistics.index>li.fandom:before {
  content: "";
  position: absolute;
  z-index: 31;
  left: 16.5px;
  top: -110px;
  width: 217.5px;
  height: 132px;
  background: url("https://i.imgur.com/qFhavlm.png") 0 0 no-repeat;
  background-size: 217.5px 132px;
}
#main ul.statistics.index>li.fandom>h5.heading {
  position: relative;
  z-index: 30;
  box-sizing: border-box;
  display: flex;
  align-items: center;
  min-height: 48px;
  margin: 0;
  padding: .42em 1em .46em .85em;
  border: 1px solid #0000;
  border-image: url("https://i.imgur.com/t0Dc0be.png") 80 88 68 76 stretch;
  border-image-width: 30px 33px 26px 28px;
  border-image-outset: 24px 24px 2px 2px;
  background: #38241c url("https://i.imgur.com/h99lxRy.jpeg") 0 0;
  -webkit-background-clip: border-box;
  background-clip: border-box;
  -webkit-text-fill-color: currentcolor;
  filter: none;
  transform: none;
  font-size: 1.46em;
  line-height: 1.12;
  text-transform: none;
  color: #ffe6c2;
  text-shadow: 0 -1px 0 #000;
}
#main ul.statistics.index>li.fandom>h5.heading a {
  color: #ffe6c2;
}
#main ul.statistics.index ul.index {
  position: relative;
  margin: 0;
  padding: 0;
}
#main ul.statistics.index ul.index:before,
#main ul.statistics.index ul.index:after {
  content: none;
}
#main ul.statistics.index ul.index>li,
#main ul.statistics.index ul.index>li:nth-of-type(even) {
  padding: .72em 1.1em .74em 1.2em;
}
#main ul.statistics.index ul.index>li>* {
  position: relative;
  z-index: 3;
}
#main ul.statistics.index ul.index>li>dl {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  column-gap: 1.2em;
}
#main ul.statistics.index ul.index>li>dl>dt {
  flex: 1 1 225px;
  float: none;
  width: auto;
  font-size: 1.1em;
  line-height: 1.35;
  color: #2a1108;
}
#main ul.statistics.index ul.index>li>dl>dt .words {
  font-size: .86em;
  font-weight: 400;
}
#main ul.statistics.index ul.index>li>dl>dd {
  flex: 0 1 auto;
  float: none;
  width: auto;
  margin: 0;
  padding: 0;
}
#main ul.statistics.index dl.stats {
  display: block;
  margin: .1em 0 0;
  white-space: nowrap;
  line-height: 1.7;
}
#main ul.statistics.index dl.stats dt,
#main ul.statistics.index dl.stats dd {
  display: inline;
  padding: 0 .3em 0 0;
}
#main ul.statistics.index dl.stats dt {
  font-size: .88em;
}
#main ul.statistics.index dl.stats dd:after {
  content: "  ";
  white-space: normal;
}
#main .splash .favorite>ul,
#main .splash .browse>ul {
  position: relative;
  z-index: 0;
  display: flex;
  flex-wrap: wrap;
  column-gap: 0;
  float: none;
  margin: 39px 7.2% 5.6em 0;
  padding: 0;
  border: 1px solid #0000;
  border-image: url("https://i.imgur.com/CKDDyR4.png") 184 240 200 216 stretch;
  border-image-width: 69px 90px 75px 81px;
  border-image-outset: 26px 80px 50px 6px;
}
#main .splash .favorite>ul:before,
#main .splash .favorite>ul:after,
#main .splash .browse>ul:before,
#main .splash .browse>ul:after {
  content: "";
  flex: 1 0 100%;
  box-sizing: border-box;
  height: 31.5px;
  margin: 0 -7.5px;
  border: 1px solid #0000;
  border-image: url("https://i.imgur.com/t0Dc0be.png") 80 88 68 76 stretch;
  border-image-width: 30px 33px 26px 28px;
  border-image-outset: 24px 24px 2px 2px;
  background: #38241c url("https://i.imgur.com/h99lxRy.jpeg") -60px -30px;
}
#main .splash .favorite>ul:before,
#main .splash .browse>ul:before {
  z-index: 1;
}
#main .splash .favorite>ul:after,
#main .splash .browse>ul:after {
  z-index: -3;
}
#main .splash .favorite>ul>li,
#main .splash .browse>ul>li {
  position: relative;
  flex: 1 1 auto;
  float: none;
  box-sizing: border-box;
  width: auto;
  min-width: 0;
  max-width: none;
  margin: 0;
  padding: 0;
  background: #7a4422;
}
#main .splash .favorite>ul>li:after,
#main .splash .browse>ul>li:after {
  content: "";
  position: absolute;
  z-index: -2;
  left: 100%;
  top: 0;
  width: 22.5px;
  height: 100%;
  background: #b04a26 url("https://i.imgur.com/ei3Krw3.jpeg") 0 0 no-repeat;
  background-size: 100% 100%;
  transform: skewY(-45deg);
  transform-origin: 0 0;
}
#main .splash .favorite>ul>li>a:before,
#main .splash .browse>ul>li>a:before {
  content: none;
}
#main .splash .favorite>ul>li>a,
#main .splash .browse>ul>li>a {
  position: relative;
  display: flex;
  align-items: center;
  justify-content: center;
  box-sizing: border-box;
  height: 100%;
  min-height: 46.5px;
  margin: 0;
  padding: .56em 1em .3em;
  border: 1px solid #0000;
  border-image: url("https://i.imgur.com/KLZWlSZ.png") 22 26 22 26 stretch;
  border-image-width: 8px 10px 8px 10px;
  border-image-outset: 0;
  background: #f4d6a4 url("https://i.imgur.com/TCF4qQn.jpeg") -45px -22.5px;
  box-shadow: none;
  font-size: 1.24em;
  line-height: 1.16;
  text-align: center;
  color: #2a1108;
  text-shadow: 0 1px 0 #fff3d6b3;
  transition: transform .16s ease;
}
#main .splash .favorite>ul>li:nth-child(3n+2)>a,
#main .splash .browse>ul>li:nth-child(3n+2)>a {
  background: #f4d6a4 url("https://i.imgur.com/1ZrSlHK.jpeg") -232.5px -315px;
}
#main .splash .favorite>ul>li:nth-child(4n+1)>a,
#main .splash .browse>ul>li:nth-child(4n+1)>a {
  background: #f4d6a4 url("https://i.imgur.com/hT5828s.jpeg") -90px -157.5px;
}
#main .splash .favorite>ul>li:nth-child(5n):after,
#main .splash .browse>ul>li:nth-child(5n):after {
  background-image: url("https://i.imgur.com/idez0Mx.jpeg");
}
#main .splash .favorite>ul>li:nth-child(5n)>a,
#main .splash .browse>ul>li:nth-child(5n)>a {
  border-image: url("https://i.imgur.com/F9HUgdP.png") 22 26 22 26 stretch;
  border-image-width: 8px 10px 8px 10px;
  border-image-outset: 0;
  background: #fbecd2 url("https://i.imgur.com/Oek7Xje.jpeg") -180px -450px;
}
#main .splash .favorite>ul>li:nth-child(7n+3):after,
#main .splash .browse>ul>li:nth-child(7n+3):after {
  background-image: url("https://i.imgur.com/I6awJjJ.jpeg");
}
#main .splash .favorite>ul>li:nth-child(7n+3)>a,
#main .splash .browse>ul>li:nth-child(7n+3)>a {
  border-image: url("https://i.imgur.com/Cy9jpnG.png") 22 26 22 26 stretch;
  border-image-width: 8px 10px 8px 10px;
  border-image-outset: 0;
  background: #38241c url("https://i.imgur.com/h99lxRy.jpeg") -135px -225px;
  color: #fff0d2;
  text-shadow: 0 -1px 0 #000;
}
#main .splash .favorite>ul>li:nth-child(9n+6):after,
#main .splash .browse>ul>li:nth-child(9n+6):after {
  background-image: url("https://i.imgur.com/9rftuOP.jpeg");
}
#main .splash .favorite>ul>li:nth-child(9n+6)>a,
#main .splash .browse>ul>li:nth-child(9n+6)>a {
  border-image: url("https://i.imgur.com/rann7Na.png") 22 26 22 26 stretch;
  border-image-width: 8px 10px 8px 10px;
  border-image-outset: 0;
  background: #d63a1c url("https://i.imgur.com/M84iUYD.jpeg") -67.5px -105px;
  color: #fff0d2;
  text-shadow: 0 -1px 0 #7a1504;
}
#main li.bookmark.blurb:before,
#main li.bookmark.blurb:after {
  content: none;
}
#main.dashboard li.blurb>.header,
#main.dashboard li.blurb>ul.tags,
#main.dashboard li.blurb>blockquote {
  width: 346.5px;
  margin-right: 18px;
}
#main .bookmark p.status {
  margin: 0 67.5px .6em 0;
}
#main .bookmark p.status a>span,
#main .bookmark p.status span.rec,
#main .bookmark p.status span.private {
  box-shadow: none;
}
#main .bookmark p.status span.rec,
#main li.user.short p.status span.rec {
  padding: .04em .42em .08em;
  border: 3px solid #b3240cd9;
  border-radius: 3.75px;
  background: none;
  color: #b3240cd9;
  font-size: 1.44em;
}
#main .bookmark p.status span.private {
  padding: .3em .8em .36em;
  background: #38241c url("https://i.imgur.com/h99lxRy.jpeg");
  box-shadow: 2.25px 3px 3.75px #5a2c0c80;
}
#main .bookmark p.status span.public {
  border-bottom: 2px solid #1c0a0799;
  padding: 0 0 .1em;
}
#main li.bookmark.blurb:has(>.user.module) {
  padding-bottom: 0;
  border-width: 0;
}
#main li.bookmark.blurb .user.module {
  position: relative;
  z-index: 0;
  margin: 0 -4.976%;
  padding: 64.5px 4.976% 1.5em;
  border: 0;
  background: none;
  box-shadow: none;
}
#main li.bookmark.blurb .user.module:before {
  content: "";
  position: absolute;
  z-index: -1;
  left: 0;
  right: 0;
  top: 48px;
  bottom: 0;
  height: auto;
  margin: 0;
  border: 0 solid #0000;
  border-image: url("https://i.imgur.com/BR3K79K.png") 80 88 68 76 stretch;
  border-image-width: 30px 33px 26px 28px;
  border-image-outset: 24px 24px 2px 2px;
  background: #fbecd2 url("https://i.imgur.com/Oek7Xje.jpeg") 0 -225px;
}
#main li.bookmark.blurb .user.module:after {
  content: "";
  position: absolute;
  z-index: -1;
  left: -3px;
  right: -78px;
  top: -6px;
  width: auto;
  max-width: none;
  height: 64.5px;
  border: 0 solid #0000;
  border-image: url("https://i.imgur.com/XjUCErm.png") 0 616 0 48 fill stretch;
  border-image-width: 0 231px 0 18px;
}
#main li.blurb blockquote.notes {
  border-left: 0;
  padding: 0;
  font-size: 1.08em;
}
#main ol.bookmark:has(>li.user.short) {
  position: relative;
  z-index: 0;
  margin: 88.5px 7.2% 7em 0;
  padding: 0;
  border: 1px solid #0000;
  border-image: url("https://i.imgur.com/CKDDyR4.png") 184 240 200 216 stretch;
  border-image-width: 69px 90px 75px 81px;
  border-image-outset: 26px 80px 50px 6px;
}
#main ol.bookmark:has(>li.user.short)>li.bookmark.blurb {
  margin: 0;
  border-width: 1px;
  border-image: url("https://i.imgur.com/7MoEFxg.png") 80 88 68 76 stretch;
  border-image-width: 30px 33px 26px 28px;
  border-image-outset: 24px 24px 2px 2px;
  background: #f7daa8 url("https://i.imgur.com/TCF4qQn.jpeg");
  transform: none;
}
#main ol.bookmark:has(>li.user.short)>li.user.short {
  margin: 0;
  padding: 1.05em 4.2% 1em;
  box-shadow: none;
  transform: none;
  transition: left .18s ease;
}
#main ol.bookmark:has(>li.user.short)>li.user.short:before,
#main ol.bookmark:has(>li.user.short)>li.user.short:after {
  content: none;
}
#main ol.bookmark:has(>li.user.short)>li.user.short:hover {
  left: 19.5px;
}
#main ol.bookmark>li.user.short>ul.tags,
#main ol.bookmark>li.user.short>ul.meta {
  display: inline;
  float: none;
  clear: none;
  width: auto;
  margin: 0;
}
#main ol.bookmark>li.user.short>.header {
  margin-bottom: .2em;
}
#main ol.bookmark>li.user.short>.header {
  max-width: none;
}
#main ol.bookmark>li.user.short>blockquote {
  max-width: 46em;
  margin: .5em 0 .1em;
}
#main form.inbox ol.comment.index {
  position: relative;
  z-index: 0;
  margin: 36px 7.2% 4em 0;
  padding: 0;
  border: 1px solid #0000;
  border-image: url("https://i.imgur.com/CKDDyR4.png") 184 240 200 216 stretch;
  border-image-width: 69px 90px 75px 81px;
  border-image-outset: 26px 80px 50px 6px;
  background: none;
}
#main form.inbox li.comment {
  position: relative;
  left: 0;
  margin: 0;
  padding: 1.35em 1.6em 1.1em 13.5px;
  min-height: 108px;
  box-sizing: border-box;
  border: 1px solid #0000;
  border-image: url("https://i.imgur.com/7MoEFxg.png") 80 88 68 76 stretch;
  border-image-width: 30px 33px 26px 28px;
  border-image-outset: 24px 24px 2px 2px;
  background: #f1d09b url("https://i.imgur.com/1ZrSlHK.jpeg") 0 0;
  box-shadow: none;
  transform: none;
}
#main form.inbox li.comment:nth-child(even) {
  border-image: url("https://i.imgur.com/7BhuWsr.png") 80 88 68 76 stretch;
  border-image-width: 30px 33px 26px 28px;
  border-image-outset: 24px 24px 2px 2px;
  background: #f1d09b url("https://i.imgur.com/hT5828s.jpeg") -120px -67.5px;
}
#main form.inbox li.comment.unread {
  left: 27px;
  margin: 0;
  padding-right: 43.5px;
  border: 1px solid #0000;
  border-image: url("https://i.imgur.com/iinuvJj.png") 80 152 68 76 stretch;
  border-image-width: 30px 57px 26px 28px;
  border-image-outset: 24px 24px 2px 2px;
  background: #f4d6a4 url("https://i.imgur.com/TCF4qQn.jpeg") -45px -150px;
  box-shadow: none;
}
#main form.inbox li.comment.unread:after {
  content: none;
}
#main form.inbox li.comment div.icon {
  left: 30px;
  top: 25.5px;
  max-width: 58.5px;
}
#main form.inbox span.unread,
#main form.inbox span.replied {
  border: 2px solid #b3240cd9;
  border-radius: 3.75px;
  background: none;
  box-shadow: none;
  color: #b3240cd9;
  font-weight: 700;
}
#main form.inbox span.replied {
  border-color: #1c0a07b3;
  color: #1c0a07cc;
}
#main ol.chapter.index {
  position: relative;
  z-index: 0;
  max-width: 570px;
  margin: 40.5px 7.2% 6em 0;
  padding: 0;
  border: 1px solid #0000;
  border-image: url("https://i.imgur.com/CKDDyR4.png") 184 240 200 216 stretch;
  border-image-width: 69px 90px 75px 81px;
  border-image-outset: 26px 80px 50px 6px;
  background: none;
}
#main ol.chapter.index>li {
  display: flex;
  flex-wrap: wrap;
  align-items: baseline;
  justify-content: space-between;
  column-gap: 1em;
  padding: .62em 1.3em .5em;
}
#main ol.chapter.index>li,
#main ul.statistics.index ul.index>li,
#main ol.bookmark:has(>li.user.short)>li {
  position: relative;
  min-height: 39px;
  margin: 0;
  box-sizing: border-box;
  border: 1px solid #0000;
  border-image: url("https://i.imgur.com/6yZvai9.png") 80 88 68 76 stretch;
  border-image-width: 30px 33px 26px 28px;
  border-image-outset: 24px 24px 2px 2px;
  background: #f4d6a4 url("https://i.imgur.com/TCF4qQn.jpeg") 0 0;
  transition: transform .18s ease;
}
#main ol.chapter.index>li:nth-child(3n+2),
#main ul.statistics.index ul.index>li:nth-child(3n+2),
#main ol.bookmark:has(>li.user.short)>li:nth-child(3n+2) {
  border: 1px solid #0000;
  border-image: url("https://i.imgur.com/bMzpHw9.png") 80 88 68 76 stretch;
  border-image-width: 30px 33px 26px 28px;
  border-image-outset: 24px 24px 2px 2px;
  background: #f4d6a4 url("https://i.imgur.com/1ZrSlHK.jpeg") -30px -232.5px;
}
#main ol.chapter.index>li:nth-child(3n),
#main ul.statistics.index ul.index>li:nth-child(3n),
#main ol.bookmark:has(>li.user.short)>li:nth-child(3n) {
  border: 1px solid #0000;
  border-image: url("https://i.imgur.com/5aUE51C.png") 80 88 68 76 stretch;
  border-image-width: 30px 33px 26px 28px;
  border-image-outset: 24px 24px 2px 2px;
  background: #f4d6a4 url("https://i.imgur.com/hT5828s.jpeg") -157.5px -90px;
}
#main ol.chapter.index>li:nth-child(4n+2),
#main ul.statistics.index ul.index>li:nth-child(4n+2),
#main ol.bookmark:has(>li.user.short)>li:nth-child(4n+2) {
  left: 6.75px;
  background-position: -135px -390px;
}
#main ol.chapter.index>li:nth-child(7n+4),
#main ul.statistics.index ul.index>li:nth-child(7n+4),
#main ol.bookmark:has(>li.user.short)>li:nth-child(7n+4) {
  left: -5.25px;
  background-position: -67.5px -480px;
}
#main ol.chapter.index>li:nth-child(5n+3),
#main ul.statistics.index ul.index>li:nth-child(5n+3),
#main ol.bookmark:has(>li.user.short)>li:nth-child(5n+3) {
  left: 3px;
}
#main ol.chapter.index>li:nth-child(20n+1),
#main ul.statistics.index ul.index>li:nth-child(20n+1),
#main ol.bookmark:has(>li.user.short)>li:nth-child(20n+1),
#main form.inbox li.comment:nth-child(20n+1) {
  z-index: 20;
}
#main ol.chapter.index>li:nth-child(20n+2),
#main ul.statistics.index ul.index>li:nth-child(20n+2),
#main ol.bookmark:has(>li.user.short)>li:nth-child(20n+2),
#main form.inbox li.comment:nth-child(20n+2) {
  z-index: 19;
}
#main ol.chapter.index>li:nth-child(20n+3),
#main ul.statistics.index ul.index>li:nth-child(20n+3),
#main ol.bookmark:has(>li.user.short)>li:nth-child(20n+3),
#main form.inbox li.comment:nth-child(20n+3) {
  z-index: 18;
}
#main ol.chapter.index>li:nth-child(20n+4),
#main ul.statistics.index ul.index>li:nth-child(20n+4),
#main ol.bookmark:has(>li.user.short)>li:nth-child(20n+4),
#main form.inbox li.comment:nth-child(20n+4) {
  z-index: 17;
}
#main ol.chapter.index>li:nth-child(20n+5),
#main ul.statistics.index ul.index>li:nth-child(20n+5),
#main ol.bookmark:has(>li.user.short)>li:nth-child(20n+5),
#main form.inbox li.comment:nth-child(20n+5) {
  z-index: 16;
}
#main ol.chapter.index>li:nth-child(20n+6),
#main ul.statistics.index ul.index>li:nth-child(20n+6),
#main ol.bookmark:has(>li.user.short)>li:nth-child(20n+6),
#main form.inbox li.comment:nth-child(20n+6) {
  z-index: 15;
}
#main ol.chapter.index>li:nth-child(20n+7),
#main ul.statistics.index ul.index>li:nth-child(20n+7),
#main ol.bookmark:has(>li.user.short)>li:nth-child(20n+7),
#main form.inbox li.comment:nth-child(20n+7) {
  z-index: 14;
}
#main ol.chapter.index>li:nth-child(20n+8),
#main ul.statistics.index ul.index>li:nth-child(20n+8),
#main ol.bookmark:has(>li.user.short)>li:nth-child(20n+8),
#main form.inbox li.comment:nth-child(20n+8) {
  z-index: 13;
}
#main ol.chapter.index>li:nth-child(20n+9),
#main ul.statistics.index ul.index>li:nth-child(20n+9),
#main ol.bookmark:has(>li.user.short)>li:nth-child(20n+9),
#main form.inbox li.comment:nth-child(20n+9) {
  z-index: 12;
}
#main ol.chapter.index>li:nth-child(20n+10),
#main ul.statistics.index ul.index>li:nth-child(20n+10),
#main ol.bookmark:has(>li.user.short)>li:nth-child(20n+10),
#main form.inbox li.comment:nth-child(20n+10) {
  z-index: 11;
}
#main ol.chapter.index>li:nth-child(20n+11),
#main ul.statistics.index ul.index>li:nth-child(20n+11),
#main ol.bookmark:has(>li.user.short)>li:nth-child(20n+11),
#main form.inbox li.comment:nth-child(20n+11) {
  z-index: 10;
}
#main ol.chapter.index>li:nth-child(20n+12),
#main ul.statistics.index ul.index>li:nth-child(20n+12),
#main ol.bookmark:has(>li.user.short)>li:nth-child(20n+12),
#main form.inbox li.comment:nth-child(20n+12) {
  z-index: 9;
}
#main ol.chapter.index>li:nth-child(20n+13),
#main ul.statistics.index ul.index>li:nth-child(20n+13),
#main ol.bookmark:has(>li.user.short)>li:nth-child(20n+13),
#main form.inbox li.comment:nth-child(20n+13) {
  z-index: 8;
}
#main ol.chapter.index>li:nth-child(20n+14),
#main ul.statistics.index ul.index>li:nth-child(20n+14),
#main ol.bookmark:has(>li.user.short)>li:nth-child(20n+14),
#main form.inbox li.comment:nth-child(20n+14) {
  z-index: 7;
}
#main ol.chapter.index>li:nth-child(20n+15),
#main ul.statistics.index ul.index>li:nth-child(20n+15),
#main ol.bookmark:has(>li.user.short)>li:nth-child(20n+15),
#main form.inbox li.comment:nth-child(20n+15) {
  z-index: 6;
}
#main ol.chapter.index>li:nth-child(20n+16),
#main ul.statistics.index ul.index>li:nth-child(20n+16),
#main ol.bookmark:has(>li.user.short)>li:nth-child(20n+16),
#main form.inbox li.comment:nth-child(20n+16) {
  z-index: 5;
}
#main ol.chapter.index>li:nth-child(20n+17),
#main ul.statistics.index ul.index>li:nth-child(20n+17),
#main ol.bookmark:has(>li.user.short)>li:nth-child(20n+17),
#main form.inbox li.comment:nth-child(20n+17) {
  z-index: 4;
}
#main ol.chapter.index>li:nth-child(20n+18),
#main ul.statistics.index ul.index>li:nth-child(20n+18),
#main ol.bookmark:has(>li.user.short)>li:nth-child(20n+18),
#main form.inbox li.comment:nth-child(20n+18) {
  z-index: 3;
}
#main ol.chapter.index>li:nth-child(20n+19),
#main ul.statistics.index ul.index>li:nth-child(20n+19),
#main ol.bookmark:has(>li.user.short)>li:nth-child(20n+19),
#main form.inbox li.comment:nth-child(20n+19) {
  z-index: 2;
}
#main ol.chapter.index>li:nth-child(20n+20),
#main ul.statistics.index ul.index>li:nth-child(20n+20),
#main ol.bookmark:has(>li.user.short)>li:nth-child(20n+20),
#main form.inbox li.comment:nth-child(20n+20) {
  z-index: 1;
}
#main ol.chapter.index>li:nth-child(20n+20),
#main ol.chapter.index>li:nth-child(20n+21),
#main ul.statistics.index ul.index>li:nth-child(20n+20),
#main ul.statistics.index ul.index>li:nth-child(20n+21),
#main ol.bookmark:has(>li.user.short)>li:nth-child(20n+20),
#main ol.bookmark:has(>li.user.short)>li:nth-child(20n+21) {
  left: 0;
}
#main ol.chapter.index>li:nth-child(20n+21),
#main ul.statistics.index ul.index>li:nth-child(20n+21),
#main ol.bookmark:has(>li.user.short)>li:nth-child(20n+21) {
  border-image: url("https://i.imgur.com/LjKbNRx.png") 80 88 68 76 stretch;
  border-image-width: 30px 33px 26px 28px;
  border-image-outset: 24px 24px 2px 2px;
}
#main ol.chapter.index>li:hover {
  transform: translateX(25.5px);
}
#main ol.chapter.index>li>a {
  border: 0;
  background: none;
  font-family: Impact,Haettenschweiler,"DIN Condensed","Arial Narrow Bold",Anton,"Avenir Next Condensed","Roboto Condensed","sans-serif-condensed","Liberation Sans Narrow",sans-serif;
  font-synthesis: none;
  font-weight: 700;
  font-size: 1.31em;
  line-height: 1.2;
  color: #2a1108;
  text-shadow: 0 1px 0 #fff3d6b3;
}
#main ol.chapter.index>li>a:hover {
  color: #a81f07;
}
#footer {
  margin: 0;
  padding: 2.2em 0 3em;
  background: #1c0a07;
  background-image: linear-gradient(#4a2318 0,#2a120c 52.5px,#1c0a07 157.5px);
}
#footer:before {
  content: "";
  display: block;
  position: relative;
  left: 50%;
  bottom: auto;
  width: 1320px;
  height: 247.5px;
  margin: -231px 0 0 -660px;
  background: url("https://i.imgur.com/iQvRTGM.png") 50% 100% no-repeat;
  background-size: 1320px 247.5px;
}
#footer .actions a,
#footer .actions a:hover,
#footer .actions a:focus,
#footer button,
#footer button:hover {
  margin: 0;
  padding: 0;
  border: 0;
  border-image: none;
  background: none;
  text-shadow: none;
  transform: none;
  color: #edcf9e;
}
#footer .actions a:hover,
#footer .actions a:focus,
#footer button:hover {
  color: #fff4da;
}
#inner {
  padding-top: 3.9em;
  padding-bottom: 247.5px;
}
body,
body.javascript {
  font-size: 87.5%;
}
#header {
  max-width: 1090px;
}
#header h1.heading {
  max-width: 682px;
  min-height: 256px;
  margin-right: auto;
  margin-left: 0;
}
#inner,
#footer ul.navigation {
  max-width: 1040px;
}
#main,
#main.dashboard,
#main.errors,
#main.session {
  flex-basis: 500px;
  max-width: 860px;
}
#main.filtered,
#main.dashboard {
  max-width: 1040px;
}
#inner:before {
  margin-left: -722px;
}
#inner:after {
  margin-left: 493px;
}
#main h2.heading {
  font-size: 3.5em;
}
#main>h2.heading:has(>a.tag:last-child) {
  font-size: 1.1em;
}
#main>h2.heading>a.tag:last-child {
  font-size: 3.4em;
}
#main .home>.header h2.heading,
#main.dashboard>h2.heading {
  font-size: 3.3em;
}
#main #workskin h2.title {
  font-size: 4em;
}
#main .splash h3.heading {
  font-size: 2.9em;
}
#dashboard,
#dashboard.own {
  flex-basis: 178px;
}
#main ol.chapter.index {
  max-width: 640px;
}
#main dl.work.meta>dt {
  min-width: 112px;
}
#header #greeting .user>li {
  margin: 0 0 8px 17px;
}
#header #greeting .user>li>a,
#header #login .user>a {
  font-size: .97em;
}
#main.filtered li.blurb>.header,
#main.filtered li.blurb>ul.tags,
#main.filtered li.blurb>blockquote {
  width: 392px;
  margin-right: 18px;
}
#main.dashboard li.blurb>.header,
#main.dashboard li.blurb>ul.tags,
#main.dashboard li.blurb>blockquote {
  width: 432px;
  margin-right: 18px;
}
#header h1.heading {
  max-width: none;
}
#header h1.heading a {
  max-width: 682px;
}
#header h1.heading:before {
  left: auto;
  right: -8px;
  width: 56vw;
  transform: none;
}
#header .primary>li.search {
  flex: 0 1 292px;
  margin: .2em 0 .2em auto;
  padding: .12em .9em .16em;
}
#header #search input.text {
  height: 1.9em;
  font-size: 1em;
}
#header #search input.button {
  font-size: 1.2em;
}
#header .search [role="tooltip"] {
  z-index: 60;
  padding: .5em .8em;
  border: 0;
  background: #2c1a14 url("https://i.imgur.com/h99lxRy.jpeg");
  box-shadow: 9px 12px 14px #1a0502b3,inset 0 1px 0 #ffffff2e;
  color: #fff0d2;
}
#header .search input:focus+[role="tooltip"] {
  left: -.9em;
  right: -.9em;
  top: 3.3em;
}
#main a:hover,
#main a.tag:hover,
#main li.warnings a.tag:hover,
#main li.relationships a.tag:hover,
#main dd.relationship a.tag:hover,
#main li.blurb .header h4.heading a:hover,
#main li.blurb .header h5.heading a:hover,
#main .listbox .heading a.tag:visited:hover,
#main .splash .favorite li a:hover,
#main .splash .browse li a:hover {
  background-color: #0000;
  color: #b3240c;
  border-bottom-color: #b3240c;
}
#main form.filters a:hover,
#main #add_comment a:hover,
#main #bookmark-form a:hover,
#main li.mystery a:hover,
#main .secondary a:hover,
#footer a:hover,
#footer button:hover {
  background: none;
  color: #ffb494;
  border-bottom-color: #ffb494;
}
#main>h2.heading a:hover,
#main>.navigation a:hover,
#main>ul.actions>li>a:hover,
#main .splash .link a:hover,
#main .splash p.note a:hover,
#main #kudos p.kudos a:hover {
  color: #fff4da;
  border-bottom-color: #fff4da;
}
li.blurb,
#main li.comment {
  background-image: linear-gradient(#fbe8c6b8,#fbe8c6b8),url("https://i.imgur.com/TCF4qQn.jpeg");
}
li.blurb:nth-child(3n+2),
#main li.comment.even {
  background-image: linear-gradient(#fbe8c6b8,#fbe8c6b8),url("https://i.imgur.com/1ZrSlHK.jpeg");
}
li.blurb:nth-child(3n) {
  background-image: linear-gradient(#fbe8c6b8,#fbe8c6b8),url("https://i.imgur.com/hT5828s.jpeg");
}
li.blurb.mystery {
  background-image: url("https://i.imgur.com/h99lxRy.jpeg");
}
li.blurb,
.blurb .blurb,
li.own.blurb,
li.draft.blurb {
  padding: 1.6em 30px 0;
  transition: none;
}
#main li.blurb {
  display: flex;
  flex-direction: column;
}
#main li.blurb>.header,
#main li.blurb>ul.tags,
#main li.blurb>blockquote,
#main li.blurb>ul.series,
#main li.blurb>.notice,
#main li.blurb>p.type,
#main:not(.filtered) li.blurb>.header,
#main:not(.filtered) li.blurb>ul.tags,
#main:not(.filtered) li.blurb>blockquote,
#main:not(.filtered) li.blurb>ul.series,
#main:not(.filtered) li.blurb>p.type {
  float: none;
  width: auto;
  max-width: 62em;
  margin-right: 0;
}
#main li.blurb>ul.actions,
#main li.blurb>p.actions {
  padding-top: .3em;
  margin-bottom: .6em;
}
#main li.blurb>dl.stats:has(>.hits),
#main li.blurb>dl.stats:has(>.words) {
  position: relative;
  order: 5;
  display: flex;
  flex-wrap: wrap;
  column-gap: 0;
  min-width: 0;
  margin: 1.1em -30px 0;
  padding: 0;
  border: 0;
  border-top: 2px solid #6b3517;
  background: #6b3517;
  box-shadow: 0 -1px 0 #fff3d6cc;
}
#main li.blurb>dl.stats:has(>.hits)>dd,
#main li.blurb>dl.stats:has(>.words)>dd,
#main li.blurb>dl.stats:has(>.hits)>dd.kudos {
  order: 0;
  position: relative;
  flex: 1 1 auto;
  box-sizing: border-box;
  min-width: 78px;
  margin: 0;
  padding: .5em .7em .55em;
  border: 1px solid #0000;
  border-image: url("https://i.imgur.com/KLZWlSZ.png") 22 26 22 26 stretch;
  border-image-width: 8px 10px 8px 10px;
  border-image-outset: 0;
  background: #f7dfb4 linear-gradient(#fbe8c680,#fbe8c680);
  background-image: linear-gradient(#fbe8c680,#fbe8c680),url("https://i.imgur.com/DEgcoN0.jpeg");
  background-size: auto,260px 260px;
  text-align: center;
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif;
  font-size: 1.02em;
  font-weight: 700;
  letter-spacing: 0;
  line-height: 1.3;
  color: #2a1108;
}
#main li.blurb>dl.stats:has(>.hits)>dd:nth-of-type(3n+2) {
  background-position: 0 0,-90px -140px;
}
#main li.blurb>dl.stats:has(>.hits)>dd:nth-of-type(3n) {
  background-position: 0 0,-190px -60px;
}
#main li.blurb>dl.stats:has(>.hits)>dd[class]:before,
#main li.blurb>dl.stats:has(>.words)>dd[class]:before {
  display: block;
  float: none;
  margin: 0;
  font-size: .8em;
  font-weight: 400;
}
#main li.blurb>dl.stats>dd.kudos:before {
  content: "Kudos";
}
#main li.blurb>dl.stats>dd.kudos:after {
  content: none;
}
#main li.blurb>dl.stats>dd.kudos a {
  font: inherit;
}
#main li.blurb>dl.stats:not(:has(>.hits)):not(:has(>.words)) {
  margin: 0 0 1em;
  padding: 0;
  border: 0;
  box-shadow: none;
}
#main li.blurb>dl.stats:has(>.hits):after,
#main li.blurb>dl.stats:has(>.words):after {
  content: "";
  display: block;
  visibility: visible;
  position: absolute;
  left: 100%;
  top: -2px;
  width: 23px;
  height: 2px;
  background: #4a1c0d;
  transform: skewY(-45deg);
  transform-origin: 0 0;
}
#main li.reading .user.module {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: space-between;
  column-gap: 1.4em;
  width: auto;
  padding: .7em 0 0;
}
#main li.reading .user.module:before {
  content: none;
}
#main li.reading .user h4.viewed {
  flex: 1 1 280px;
  margin: 0;
  padding: 0;
  background: none;
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif;
  font-size: .97em;
  font-weight: 400;
  line-height: 1.45;
}
#main li.reading .user h4.viewed span {
  font-weight: 700;
}
#main li.reading .user ul.actions {
  margin: 0;
}
#main ol.pagination {
  justify-content: flex-start;
  column-gap: 0;
  margin: 2em 0 1.8em;
}
#main ol.pagination>li {
  position: relative;
  margin: .5em 0 .8em;
}
#main ol.pagination>li>a,
#main ol.pagination>li>a:hover,
#main ol.pagination>li>.disabled {
  position: relative;
  display: block;
  box-sizing: border-box;
  min-width: 42px;
  height: 34px;
  margin: 0;
  padding: 6px 12px 0;
  border: 1px solid #0000;
  border-image: url("https://i.imgur.com/WuqsPIU.png") 70 100 80 94 stretch;
  border-image-width: 26px 38px 30px 35px;
  border-image-outset: 10px 32px 20px 4px;
  background: #f4d6a4 url("https://i.imgur.com/DEgcoN0.jpeg");
  background-size: 260px 260px;
  box-shadow: none;
  font-size: 1.2em;
  line-height: 1.15;
  text-align: center;
  color: #2a1108;
  text-shadow: 0 1px 0 #fff3d6b3;
  transition: transform .5s ease;
}
#main ol.pagination>li:nth-child(3n+2)>a {
  background-position: -90px -120px;
}
#main ol.pagination>li:nth-child(3n)>a {
  background-position: -170px -60px;
}
#main ol.pagination>li>a:hover {
  z-index: 4;
  color: #b3240c;
  transform: translate(-7px,7px);
}
#main ol.pagination>li>a.current,
#main ol.pagination>li>a.current:hover,
#main ol.pagination>li>span.current,
#main ol.pagination>li>.current {
  position: relative;
  z-index: 3;
  display: block;
  box-sizing: border-box;
  min-width: 42px;
  height: 34px;
  margin: 0;
  padding: 6px 12px 0;
  border: 1px solid #0000;
  border-image: url("https://i.imgur.com/LBXaXJg.png") 70 100 80 94 stretch;
  border-image-width: 26px 38px 30px 35px;
  border-image-outset: 10px 32px 20px 4px;
  background: #38241c url("https://i.imgur.com/h99lxRy.jpeg");
  box-shadow: none;
  font-size: 1.2em;
  line-height: 1.15;
  text-align: center;
  color: #ffe6c2;
  text-shadow: 0 -1px 0 #000;
  transform: translate(-7px,7px);
}
#main ol.pagination>li.previous {
  margin-right: 30px;
}
#main ol.pagination>li.next {
  margin-left: 30px;
}
#main ol.pagination>li.previous>a,
#main ol.pagination>li.next>a,
#main ol.pagination>li.previous>.disabled,
#main ol.pagination>li.next>.disabled {
  background: #f4d6a4 url("https://i.imgur.com/1ZrSlHK.jpeg");
}
#main ol.pagination>li>.disabled {
  color: #8a5a34;
}
#main ol.pagination>li.gap,
#main ol.pagination>li:has(>.gap) {
  align-self: center;
  padding: 0 .5em 0 1.1em;
}
#main ol.pagination .gap {
  padding: 0;
  background: none;
  font-size: 1.2em;
  color: #2a0803;
}
#main ol.year.actions>li>span.current,
#main>ul.actions>li>span.current,
#main>.navigation>ul.actions>li>span.current,
#main>.actions>ul.actions>li>span.current,
#main .header>ul.actions>li>span.current {
  margin: 0 14px 0 2px;
  border: 1px solid #0000;
  border-image: url("https://i.imgur.com/LBXaXJg.png") 70 100 80 94 stretch;
  border-image-width: 26px 38px 30px 35px;
  border-image-outset: 10px 32px 20px 4px;
  background: #38241c url("https://i.imgur.com/h99lxRy.jpeg");
  color: #fff0d2;
}
#main form.filters input:checked+.indicator,
#main form.filters dd.exclude input:checked+.indicator {
  position: relative;
  background: url("https://i.imgur.com/YhWEfVB.png") 0 0 no-repeat;
  background-size: 31.5px 21px;
}
#main form.filters .indicator:before {
  content: "";
  position: absolute;
  z-index: 1;
  display: block;
  left: 1px;
  top: 5px;
  box-sizing: border-box;
  width: 25px;
  height: 12px;
  margin: 0;
  padding: 0;
  border: 1px solid #0000;
  border-radius: 0;
  border-image: url("https://i.imgur.com/WuqsPIU.png") 70 100 80 94 stretch;
  border-image-width: 7px 10px 8px 9px;
  border-image-outset: 3px 8px 5px 1px;
  background: #f4d6a4 url("https://i.imgur.com/DEgcoN0.jpeg");
  background-size: 120px 120px;
  opacity: 0;
  transform: translate(3px,-3px);
  transition: transform .45s ease,opacity .2s ease;
}
#main form.filters input:checked+.indicator:before {
  opacity: 1;
  transform: none;
}
#main form.filters dd.exclude .indicator:before {
  border-image: url("https://i.imgur.com/ZOThjqq.png") 70 100 80 94 stretch;
  border-image-width: 7px 10px 8px 9px;
  border-image-outset: 3px 8px 5px 1px;
  background: #d63a1c url("https://i.imgur.com/M84iUYD.jpeg");
}
#main form.filters .indicator {
  position: relative;
}
#main #chapters h3.title {
  margin-left: 0;
  margin-right: 0;
}
#main dl.work.meta>dd.stats {
  padding-top: .5em;
  padding-bottom: .5em;
}
#main dl.work.meta dl.stats {
  display: flex;
  flex-wrap: wrap;
  float: none;
  column-gap: 0;
  max-width: 100%;
  margin: 0;
  padding: 0;
  border: 0;
  background: none;
  white-space: normal;
  text-align: left;
  line-height: 1.5;
}
#main dl.work.meta dl.stats dt {
  position: absolute;
  width: 1px;
  height: 1px;
  min-width: 0;
  margin: 0;
  padding: 0;
  overflow: hidden;
  clip: rect(0 0 0 0);
}
#main dl.work.meta dl.stats dd {
  display: block;
  flex: 0 0 auto;
  float: none;
  width: auto;
  margin: .1em 1.35em .1em 0;
  padding: 0;
  font-weight: 700;
  white-space: nowrap;
  color: #2a1108;
}
#main dl.work.meta dl.stats dt.status {
  position: static;
  flex: 0 0 auto;
  width: auto;
  height: auto;
  margin: .1em .4em .1em 0;
  overflow: visible;
  clip: auto;
  font-weight: 400;
  white-space: nowrap;
  color: #2a1108;
}
#main dl.work.meta dl.stats dd:before {
  margin-right: .4em;
  font-weight: 400;
}
#main dl.work.meta dl.stats dd:after {
  content: none;
}
#main dl.work.meta dl.stats dd.published:before {
  content: "Published:";
}
#main dl.work.meta dl.stats dd.words:before {
  content: "Words:";
}
#main dl.work.meta dl.stats dd.chapters:before {
  content: "Chapters:";
}
#main dl.work.meta dl.stats dd.comments:before {
  content: "Comments:";
}
#main dl.work.meta dl.stats dd.kudos:before {
  content: "Kudos:";
}
#main dl.work.meta dl.stats dd.bookmarks:before {
  content: "Bookmarks:";
}
#main dl.work.meta dl.stats dd.hits:before {
  content: "Hits:";
}
#main #feedback>ul.actions:has(#kudo_submit) {
  display: block;
}
#main #feedback>ul.actions:has(#kudo_submit)>li {
  display: inline-block;
  margin: 2.2em 1.5em 0 0;
}
#main #feedback>ul.actions:has(#kudo_submit):after {
  content: "";
  display: block;
  clear: both;
}
#main #feedback>ul.actions>li:has(#kudo_submit) {
  position: relative;
  float: left;
  display: block;
  width: 346px;
  max-width: 100%;
  aspect-ratio: 1160/740;
  margin: 46px 6px 0 -10px;
  background: url("https://i.imgur.com/Enaz8Oi.png") 0 0 no-repeat;
  background-size: 100% 100%;
}
#main #feedback>ul.actions>li:has(#kudo_submit)>form {
  display: block;
  position: absolute;
  left: 0;
  top: 38.76%;
  width: 53.59%;
  height: 61.24%;
  margin: 0;
  padding: 0;
  overflow: hidden;
  filter: drop-shadow(6px 7px 5px #2a0a0480);
  transition: filter 1.1s ease-in-out,opacity .2s linear;
}
#main #feedback>ul.actions>li:has(#kudo_submit)>form {
  overflow: clip;
}
#main #kudo_submit,
#main #kudo_submit:hover,
#main #kudo_submit:focus {
  position: absolute;
  box-sizing: border-box;
  left: 54.86%;
  top: -26.4%;
  width: 64.35%;
  height: 65.3%;
  margin: 0;
  padding: 21.9% 22% .6% .6%;
  border: 0;
  border-image: none;
  background: url("https://i.imgur.com/xA2bbcl.png") 0 0 no-repeat;
  background-size: 100% 100%;
  box-shadow: none;
  outline: 0;
  font-size: 1.12em;
  line-height: 1;
  white-space: nowrap;
  text-align: center;
  color: #fff0d2;
  text-shadow: 0 -1px 0 #7a1504;
  transform: none;
  transition: transform 1.1s ease-in-out;
}
#main #feedback>ul.actions>li:has(#kudo_submit):hover>form,
#main #feedback>ul.actions>li:has(#kudo_submit:focus-visible)>form {
  filter: drop-shadow(17px 20px 9px #2a0a0480);
}
#main #feedback>ul.actions>li:has(#kudo_submit):hover #kudo_submit,
#main #kudo_submit:focus-visible {
  transform: translate(-17%,23%);
}
#main #feedback>ul.actions>li:has(#kudo_submit):after {
  content: "\2665";
  position: absolute;
  z-index: 3;
  box-sizing: border-box;
  left: 33%;
  right: auto;
  top: -20.6%;
  bottom: auto;
  width: 34.48%;
  max-width: none;
  height: 40%;
  padding: 11.8% 11.8% 0 0;
  background: url("https://i.imgur.com/xA2bbcl.png") 0 0 no-repeat;
  background-size: 100% 100%;
  filter: drop-shadow(5px 7px 4px #2a0a0473);
  font-size: 1.3em;
  line-height: 1.6;
  text-align: center;
  color: #fff0d2;
  opacity: 0;
  transform: translate(-27.5%,131%);
  visibility: hidden;
}
#main #feedback:has(#kudos_message.notice)>ul.actions>li:has(#kudo_submit):after {
  opacity: 1;
  visibility: visible;
  transform: none;
  transition: transform 1.7s ease-in-out,opacity .25s linear;
}
#main #feedback:has(#kudos_message.notice)>ul.actions>li:has(#kudo_submit)>form {
  opacity: 0;
}
#main #kudos p.kudos {
  position: relative;
  z-index: 0;
  min-height: 0;
  margin: 7em 7.2% 60px 0;
  padding: 0 0 0 38px;
  border: 0;
  background: none;
  font-family: Impact,Haettenschweiler,"DIN Condensed","Arial Narrow Bold",Anton,"Avenir Next Condensed","Roboto Condensed","sans-serif-condensed","Liberation Sans Narrow",sans-serif;
  font-size: 1.1em;
  font-weight: 400;
  font-synthesis: none;
  line-height: 156px;
  color: #2a1108;
}
#main #kudos p.kudos:before {
  position: absolute;
  left: 0;
  bottom: 100%;
  margin: 0 0 38px;
  font-size: 2.1em;
  line-height: 1.05;
}
#main #kudos p.kudos:after {
  content: "";
  position: absolute;
  z-index: -1;
  left: -5px;
  right: -139px;
  top: 53px;
  height: 100%;
  border: 0 solid #0000;
  border-image: url("https://i.imgur.com/09hcPF6.png") 0 344 0 240 fill stretch round;
  border-image-width: 0 186px 0 130px;
}
#main #kudos p.kudos a {
  position: relative;
  z-index: 1;
  display: inline-block;
  vertical-align: bottom;
  box-sizing: border-box;
  height: 114px;
  min-width: 27px;
  margin: -25px 9px 67px -7px;
  padding: 5px 6px;
  border: 1px solid #0000;
  border-image: url("https://i.imgur.com/WuqsPIU.png") 70 100 80 94 stretch;
  border-image-width: 16px 22px 18px 21px;
  border-image-outset: 6px 19px 12px 2px;
  background: #f4d6a4 url("https://i.imgur.com/v9kjvNL.jpeg");
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif;
  font-size: 11.5px;
  font-weight: 700;
  line-height: 15px;
  text-align: center;
  overflow-wrap: anywhere;
  writing-mode: vertical-rl;
  color: #2a1108;
  transform-origin: 100% 100%;
  transition: transform .8s ease-in;
}
#main #kudos p.kudos a:nth-last-child(2),
#main #kudos p.kudos a:last-child {
  margin-right: 15px;
}
#main #kudos p.kudos a:last-child:not(:first-child) {
  margin-left: 8px;
}
#main #kudos p.kudos a:nth-child(3n+2) {
  background: #fbecd2 url("https://i.imgur.com/yn8LDQJ.jpeg");
}
#main #kudos p.kudos a:nth-child(3n) {
  background: #d9ab73 url("https://i.imgur.com/Egm2g7A.jpeg");
}
#main #kudos #kudos_more_connector {
  margin-left: 7px;
}
#main #kudos p.kudos a#kudos_more_link {
  margin-left: 8px;
  margin-right: 16px;
  border-image: url("https://i.imgur.com/ZOThjqq.png") 70 100 80 94 stretch;
  border-image-width: 16px 22px 18px 21px;
  border-image-outset: 6px 19px 12px 2px;
  background: #d63a1c url("https://i.imgur.com/M84iUYD.jpeg");
  color: #fff0d2;
}
#main #kudos p.kudos a:hover,
#main #kudos p.kudos a:focus-visible {
  z-index: 2;
  color: #b3240c;
  transform: rotate(12deg);
}
#main #kudos p.kudos a#kudos_more_link:hover {
  color: #fff;
}
#main #kudos p.kudos:not(:has(a)) {
  margin: 6.4em 7.2% 3.4em 0;
  box-sizing: border-box;
  min-height: 76px;
  padding: 1.35em 26px;
  border: 1px solid #0000;
  border-image: url("https://i.imgur.com/3LN7jzZ.png") 184 240 200 216 stretch;
  border-image-width: 69px 90px 75px 81px;
  border-image-outset: 26px 80px 50px 6px;
  background: #f7daa8;
  background-image: linear-gradient(#fbe8c6b8,#fbe8c6b8),url("https://i.imgur.com/1ZrSlHK.jpeg");
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif;
  font-size: 1em;
  line-height: 1.75;
  color: #2a1108;
}
#main #kudos p.kudos:not(:has(a)):before {
  margin-bottom: 33px;
}
#main #kudos p.kudos:not(:has(a)):after {
  content: none;
}
#main #feedback #kudos_message {
  margin: 0;
}
#main:has(>.splash) {
  max-width: 1040px;
}
#main .splash {
  display: flex;
  flex-wrap: wrap;
  align-items: flex-start;
  justify-content: space-between;
  max-width: none;
}
#main .splash>.module,
.logged-in #main .splash>.module {
  clear: none;
  float: none;
  order: 3;
  flex: 0 0 100%;
  width: 100%;
  margin: 0 0 2.4em;
  padding: 0;
}
.logged-in #main .splash>.intro,
#main .splash>.intro {
  order: 0;
}
#main .splash>.favorite,
#main .splash>.browse,
.logged-in #main .splash>.favorite,
.logged-in .logged-in #main .splash>.browse,
#main .splash>.browse {
  order: 1;
}
.logged-in #main .splash>.messages,
#main .splash>.messages {
  order: 2;
}
.logged-in #main .splash>.social,
#main .splash>.social {
  order: 4;
}
.logged-in #main .splash>.news,
#main .splash>.news {
  order: 5;
}
#main .splash:has(>.messages)>.favorite,
#main .splash:has(>.messages)>.browse,
#main .splash>.messages,
#main .splash:has(>.news)>.social,
#main .splash>.news,
.logged-in #main .splash:has(>.messages)>.favorite,
.logged-in #main .splash:has(>.messages)>.browse,
.logged-in #main .splash>.messages,
.logged-in #main .splash:has(>.news)>.social,
.logged-in #main .splash>.news {
  flex: 1 1 390px;
  width: auto;
  min-width: 0;
  max-width: 100%;
  margin-right: 0;
}
#main .splash>.messages,
#main .splash>.news,
.logged-in #main .splash>.messages,
.logged-in #main .splash>.news {
  margin-left: 0;
}
#main .splash h3.heading {
  margin: .3em 0 .2em;
}
#main .splash span.link {
  float: none;
}
#main .splash h3.heading:has(>.link) {
  margin-right: 58px;
  justify-content: space-between;
  display: flex;
  flex-wrap: wrap;
  align-items: baseline;
  column-gap: .6em;
}
#main .splash p.note {
  margin: 0 7% .4em 0;
  font-size: .95em;
  font-weight: 700;
}
#main .splash .favorite>ul,
#main .splash .browse>ul {
  width: auto;
  margin: 46px 58px 3.6em 0;
}
#main .splash .favorite>ul>li>a,
#main .splash .browse>ul>li>a {
  font-size: 1.12em;
  transition: transform .5s ease;
}
#main .splash .messages>ul,
#main .splash .news>ul,
#main .splash .social>ul {
  position: relative;
  z-index: 0;
  display: block;
  float: none;
  width: auto;
  margin: 46px 58px 4.4em 0;
  padding: 0;
  border: 1px solid #0000;
  border-image: url("https://i.imgur.com/CKDDyR4.png") 184 240 200 216 stretch;
  border-image-width: 69px 90px 75px 81px;
  border-image-outset: 26px 80px 50px 6px;
  background: none;
  box-shadow: none;
}
#main .splash .messages>ul>li,
#main .splash .messages li.comment,
#main .splash .news ul.news>li,
#main .splash .news ul.news>li:last-of-type,
#main .splash .social>ul>li {
  position: relative;
  z-index: 9;
  display: block;
  float: none;
  box-sizing: border-box;
  width: auto;
  min-height: 0;
  margin: 0;
  padding: 1em 22px .9em;
  border: 1px solid #0000;
  border-image: url("https://i.imgur.com/7MoEFxg.png") 80 88 68 76 stretch;
  border-image-width: 30px 33px 26px 28px;
  border-image-outset: 24px 24px 2px 2px;
  background: #f7daa8;
  background-image: linear-gradient(#fbe8c69e,#fbe8c69e),url("https://i.imgur.com/TCF4qQn.jpeg");
  box-shadow: none;
  opacity: 1;
}
#main .splash .messages>ul>li:nth-child(even),
#main .splash .news ul.news>li:nth-child(even) {
  z-index: 8;
  left: 5px;
  border-image: url("https://i.imgur.com/7BhuWsr.png") 80 88 68 76 stretch;
  border-image-width: 30px 33px 26px 28px;
  border-image-outset: 24px 24px 2px 2px;
  background-image: linear-gradient(#fbe8c69e,#fbe8c69e),url("https://i.imgur.com/hT5828s.jpeg");
}
#main .splash .messages>ul>li:nth-child(3),
#main .splash .news ul.news>li:nth-child(3) {
  z-index: 7;
  left: -3px;
  background-image: linear-gradient(#fbe8c69e,#fbe8c69e),url("https://i.imgur.com/1ZrSlHK.jpeg");
}
#main .splash .messages>ul>li:nth-child(4) {
  z-index: 6;
}
#main .splash .messages>ul>li:nth-child(5) {
  z-index: 5;
}
#main .splash .messages li.comment:before,
#main .splash .messages li.comment:after,
#main .splash .news ul.news>li:before,
#main .splash .news ul.news>li:after {
  content: none;
}
#main .splash .messages>ul:after,
#main .splash .news>ul:after {
  content: "";
  position: relative;
  z-index: 4;
  display: block;
  visibility: visible;
  box-sizing: border-box;
  height: 30px;
  margin: 0;
  border: 1px solid #0000;
  border-image: url("https://i.imgur.com/t0Dc0be.png") 80 88 68 76 stretch;
  border-image-width: 20px 33px 14px 28px;
  border-image-outset: 24px 24px 2px 2px;
  background: #38241c url("https://i.imgur.com/h99lxRy.jpeg") -60px -90px;
}
#main .splash .messages li.comment {
  padding-left: 96px;
}
#main .splash .messages li.comment div.icon {
  position: absolute;
  left: 24px;
  top: 24px;
  width: 52px;
  max-width: none;
  height: 52px;
  margin: 0;
  border: 0;
}
#main .splash .messages li h4.byline {
  margin: 0 0 .3em;
  padding: 0;
  background: none;
  line-height: 1.35;
}
#main .splash .messages li h4.byline .posted {
  float: none;
}
#main .splash .messages li blockquote.userstuff {
  min-height: 0;
  margin: 0 0 .5em;
  padding: 0;
  background: none;
}
#main .splash .messages li ul.actions {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  column-gap: 14px;
  margin: 0;
  padding: 0;
}
#main .splash .messages li ul.actions>li {
  display: block;
  margin: 0;
  padding: 0;
}
#main .splash .messages li ul.actions a,
#main .splash .messages li ul.actions a:hover,
#main .splash .messages li ul.actions input[type="submit"],
#main .splash .messages li ul.actions input[type="submit"]:hover {
  display: block;
  width: auto;
  height: auto;
  margin: 8px 6px 10px 0;
  padding: .22em .6em .28em;
  border: 1px solid #0000;
  border-image: url("https://i.imgur.com/LBXaXJg.png") 70 100 80 94 stretch;
  border-image-width: 16px 22px 18px 21px;
  border-image-outset: 6px 19px 12px 2px;
  background: #38241c url("https://i.imgur.com/h99lxRy.jpeg");
  box-shadow: none;
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif;
  font-size: .88em;
  font-weight: 700;
  line-height: 1.3;
  color: #fff0d2;
  text-shadow: 0 -1px 0 #000;
}
#main .splash .messages li ul.actions a:hover,
#main .splash .messages li ul.actions input[type="submit"]:hover {
  color: #ffb494;
}
#main .splash .news ul.news>li .header {
  float: none;
  margin: 0;
  padding: 0;
}
#main .splash .news li h4.heading {
  margin: 0;
  font-size: 1.45em;
  line-height: 1.12;
}
#main .splash .news li h4.heading a:hover {
  color: #b3240c;
}
#main .splash .news .meta {
  display: flex;
  flex-wrap: wrap;
  column-gap: 1em;
  margin: .35em 0 .55em;
  font-size: .88em;
  line-height: 1.5;
}
#main .splash .news blockquote.userstuff {
  float: none;
  max-width: none;
  margin: 0;
  padding: 0;
  border: 0;
  border-image: none;
  background: none;
  box-shadow: none;
}
#main .splash .news blockquote.userstuff p {
  margin: 0;
}
#main .splash .news p.jump {
  margin: .5em 0 0;
  padding: 0;
  text-align: left;
}
#main .splash .social>ul>li,
#main .splash .social>ul>li:nth-child(even) {
  padding: 0;
  border-image: url("https://i.imgur.com/6yZvai9.png") 80 88 68 76 stretch;
  border-image-width: 30px 33px 26px 28px;
  border-image-outset: 24px 24px 2px 2px;
  background: #f4d6a4 url("https://i.imgur.com/TCF4qQn.jpeg") -20px -30px;
  text-align: left;
  transition: transform .6s ease;
}
#main .splash .social>ul>li:nth-child(even) {
  z-index: 8;
  left: 9px;
  border-image: url("https://i.imgur.com/bMzpHw9.png") 80 88 68 76 stretch;
  border-image-width: 30px 33px 26px 28px;
  border-image-outset: 24px 24px 2px 2px;
  background: #f4d6a4 url("https://i.imgur.com/hT5828s.jpeg") -120px -200px;
}
#main .splash .social>ul>li:hover,
#main .splash .social>ul>li:focus-within {
  transform: translate(18px);
}
#main .splash .social a.resp-sharing-button__link,
#main .splash .social a.resp-sharing-button__link:hover {
  display: block;
  width: auto;
  margin: 0;
  padding: 0;
  border: 0;
  background: none;
  text-align: left;
}
#main .splash .social .resp-sharing-button,
#main .splash .social a:hover .resp-sharing-button,
#main .splash .social a:focus .resp-sharing-button {
  position: relative;
  display: flex;
  align-items: center;
  box-sizing: border-box;
  min-height: 56px;
  margin: 0;
  padding: .5em 1em .5em 76px;
  border: 0;
  border-radius: 0;
  background: none;
  font-size: 1.04em;
  font-weight: 700;
  line-height: 1.3;
  overflow-wrap: anywhere;
  color: #2a1108;
  text-shadow: 0 1px 0 #fff3d6a6;
}
#main .splash .social a:hover .resp-sharing-button {
  color: #b3240c;
}
#main .splash .social .resp-sharing-button__icon {
  position: absolute;
  left: 0;
  top: 0;
  bottom: 0;
  display: flex;
  align-items: center;
  justify-content: center;
  width: 60px;
  height: auto;
  margin: 0;
  border-right: 2px solid #5a1d0c8c;
  background: #d63a1c url("https://i.imgur.com/M84iUYD.jpeg") -60px -40px;
  box-shadow: inset 0 2px 1px #ff8f6aa6,inset 0 -3px 3px #6e13028c,1px 0 0 #fff3d6b3;
  fill: #fff0d2;
}
#main .splash .social .resp-sharing-button__icon svg {
  width: 26px;
  height: 26px;
  margin: 0;
  fill: #fff0d2;
}
#main .splash .readings {
  position: relative;
  min-height: 0;
}
#main .splash .readings:before {
  content: "";
  float: left;
  width: 27%;
  max-width: 150px;
  aspect-ratio: 1/1;
  margin: -4px 3% 0 -12px;
  background: url("https://i.imgur.com/lsTbseU.png") 50% 50% no-repeat;
  background-size: 100% 100%;
}
#main .splash .readings h3.heading {
  margin-right: 0;
  padding-top: .7em;
}
#main .splash .readings>ol.index {
  clear: both;
  display: block;
  float: none;
  width: auto;
  padding-top: 84px;
}
#main h3.heading:has(+.wrapper>dl.statistics) {
  margin-bottom: 0;
}
#main .wrapper>dl.statistics.meta {
  margin: -26px 0 1em -20px;
}
#main dl.statistics.meta .comment.thread {
  left: 26%;
  top: 47.6%;
}
#main dl.statistics.meta .user.subscriptions {
  left: 4.3%;
  top: 76.5%;
}
#stat_chart {
  position: relative;
  z-index: 0;
  box-sizing: border-box;
  max-width: none;
  margin: 46px 7.2% 4em 0;
  padding: 10px 0 14px;
  overflow: visible;
  border: 1px solid #0000;
  border-image: url("https://i.imgur.com/Q9VzzPR.png") 184 240 200 216 stretch;
  border-image-width: 69px 90px 75px 81px;
  border-image-outset: 26px 80px 50px 6px;
  background: #38241c url("https://i.imgur.com/h99lxRy.jpeg");
}
#stat_chart:before {
  content: none;
}
#stat_chart:after {
  content: "";
  position: absolute;
  z-index: 2;
  left: 0;
  right: 12.9%;
  top: 48px;
  height: 124px;
  background: repeating-linear-gradient(0deg,#46302600 0,#46302600 5.7px,#432c22f2 5.7px,#432c22f2 6.6px,#46302600 6.6px,#46302600 12.3px);
}
#stat_chart>div {
  max-width: 100%;
  overflow: hidden;
}
#stat_chart svg {
  position: relative;
  display: block;
  overflow: visible;
}
#stat_chart svg rect[fill="#ffffff"] {
  fill: #0000;
}
#stat_chart svg rect[fill="#cccccc"],
#stat_chart svg rect[fill="#ebebeb"] {
  fill: #fff0d21f;
}
#stat_chart svg rect[fill="#333333"] {
  fill: #c98f55;
  stroke: #c98f55;
  stroke-width: 7px;
  filter: drop-shadow(0 4px 3px #000000b3);
}
#stat_chart svg rect[fill="#993333"] {
  fill: #f4d8a8;
  filter: drop-shadow(1px -1px 0 #e6b77c) drop-shadow(1px -1px 0 #dcab6f) drop-shadow(1px -1px 0 #d6a368) drop-shadow(1px -1px 0 #d09c61) drop-shadow(1px -1px 0 #ca955b) drop-shadow(1px -1px 0 #c48f56) drop-shadow(1px -1px 0 #be8951) drop-shadow(1px -1px 0 #b8834c) drop-shadow(9px 6px 4px #000000a6);
}
#stat_chart svg g:has(>g>text)>rect[fill="#993333"] {
  filter: none;
}
#stat_chart svg text,
#stat_chart svg text[font-weight="bold"] {
  fill: #ffe6c2;
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif;
  font-weight: 700;
}
#main ul.statistics.index dl.stats {
  display: flex;
  flex-wrap: wrap;
  column-gap: 1.3em;
  white-space: normal;
}
#main ul.statistics.index dl.stats dt {
  position: absolute;
  width: 1px;
  height: 1px;
  min-width: 0;
  margin: 0;
  padding: 0;
  overflow: hidden;
  clip: rect(0 0 0 0);
}
#main ul.statistics.index dl.stats dd {
  display: block;
  margin: 0;
  padding: 0;
  white-space: nowrap;
}
#main ul.statistics.index ul.index dl.stats dd:before {
  margin-right: .35em;
  font-size: .92em;
  font-weight: 400;
}
#main ul.statistics.index dl.stats dd:after {
  content: none;
}
#main ul.statistics.index ul.index dl.stats dd.subscriptions:before {
  content: "Subscriptions";
}
#main ul.statistics.index ul.index dl.stats dd.hits:before {
  content: "Hits";
}
#main ul.statistics.index ul.index dl.stats dd.kudos:before {
  content: "Kudos";
}
#main ul.statistics.index ul.index dl.stats dd.comments:before {
  content: "Comment threads";
}
#main ul.statistics.index ul.index dl.stats dd.bookmarks:before {
  content: "Bookmarks";
}
#main .home>.primary:not(:has(.icon img))>.icon:after {
  content: none;
}
#main .home>.primary:not(:has(.icon img))>.icon {
  display: none;
}
#main .skins.home>.primary {
  position: relative;
  float: none;
  min-height: 0;
  margin: 0;
}
#main .skins.home>.primary blockquote.userstuff,
#main .skins.home>.primary dl.stats {
  clear: none;
  margin: .4em 0;
  padding: 0;
  text-align: left;
}
#main .skins .css.module>blockquote,
#main .skins .parents.module>ul {
  position: relative;
  margin: 40px 7.2% 3.6em 0;
  padding: 1.3em 26px;
  border: 1px solid #0000;
  border-image: url("https://i.imgur.com/H7Wrgbt.png") 184 240 200 216 stretch;
  border-image-width: 69px 90px 75px 81px;
  border-image-outset: 26px 80px 50px 6px;
  background: #fbecd2 url("https://i.imgur.com/Oek7Xje.jpeg") 50% 0 repeat-y;
}
#main .skins .css.module pre {
  max-height: 34em;
  overflow: auto;
  white-space: pre-wrap;
  color: #2a1108;
}
#main .heading abbr {
  border: 0;
  text-decoration: none;
}
#footer {
  margin: 0;
  padding: 1px 0 3em;
  background-color: #2c1a14;
  background-image: linear-gradient(#5a2c1be0,#844a30c7),url("https://i.imgur.com/QAKaTlb.jpeg"),linear-gradient(#c48a5e,#6b3a22),linear-gradient(#0a030200,#0a0302d9),url("https://i.imgur.com/h99lxRy.jpeg");
  background-size: 100% 142px,1700px 142px,100% 4px,100% 100%,auto;
  background-position: 0 0,50% 0,0 142px,0 0,0 0;
  background-repeat: no-repeat,repeat-x,no-repeat,no-repeat,repeat;
  box-shadow: none;
}
#footer:before {
  width: 1320px;
  height: 279px;
  margin: -140px 0 0 -660px;
  background: url("https://i.imgur.com/iQvRTGM.png") 50% 0 no-repeat;
  background-size: 1320px 279px;
}
#footer ul.navigation {
  padding-top: 1.6em;
}
#main.system .splash .userstuff {
  max-width: none;
  margin: .8em 0 1em;
  padding: 0;
  border: 0;
  border-image: none;
  background: none;
  box-shadow: none;
}
#main.system .splash .userstuff:before,
#main.system .splash .userstuff:after {
  content: none;
}
#main.system .splash .messages li blockquote.userstuff {
  margin: 0 0 .5em;
}
#main.system .splash .news li blockquote.userstuff {
  margin: 0;
}
#main .splash .messages li h4.byline .posted {
  margin-left: 0;
  display: inline-block;
  white-space: nowrap;
}
#main .splash .social>ul {
  margin-top: 176px;
}
#main .splash .social>ul:before {
  content: "";
  position: absolute;
  z-index: 10;
  left: 74px;
  top: -110px;
  width: 217.5px;
  height: 132px;
  background: url("https://i.imgur.com/qFhavlm.png") 0 0 no-repeat;
  background-size: 100% 100%;
}
#main.filtered li.blurb>.header,
#main.filtered li.blurb>ul.tags,
#main.filtered li.blurb>blockquote,
#main.filtered li.blurb>ul.series,
#main.dashboard li.blurb>.header,
#main.dashboard li.blurb>ul.tags,
#main.dashboard li.blurb>blockquote,
#main.dashboard li.blurb>ul.series {
  width: auto;
  margin-left: 0;
  margin-right: 0;
}
#main li.blurb>blockquote {
  margin-left: 0;
}
#main #feedback>ul.actions>li:has(#kudo_submit):before {
  content: none;
}
#main #chapters h3.title {
  padding-left: .9em;
}
#main #add_comment p.submit input[type="submit"],
#main #add_comment p.submit input[type="submit"]:hover,
#main .comment form p.submit input[type="submit"],
#main #bookmark-form p.submit input[type="submit"] {
  margin: 0 16px 14px 0;
  padding: .34em 1em .42em;
  border: 1px solid #0000;
  border-image: url("https://i.imgur.com/ZOThjqq.png") 70 100 80 94 stretch;
  border-image-width: 26px 38px 30px 35px;
  border-image-outset: 10px 32px 20px 4px;
  background: #d63a1c url("https://i.imgur.com/M84iUYD.jpeg");
  color: #fff0d2;
  text-shadow: 0 -1px 0 #7a1504;
}
#main li.blurb ul.actions a:hover,
#main li.blurb ul.actions input:hover,
#main li.blurb ul.actions button:hover,
#main form.inbox fieldset.actions a:hover,
#main form.inbox fieldset.actions input:hover {
  color: #ffb494;
  border-bottom-color: #0000;
}
#main .comment ul.actions a:hover,
#main .comment ul.actions label:hover {
  background: none;
  color: #b3240c;
  border-bottom-color: #b3240c;
}
#main .home>.listbox>.index>li:not(.blurb) a:hover {
  color: #fff4da;
  border-bottom-color: #fff4da;
}
#main li.own.bookmark.blurb {
  border-image: url("https://i.imgur.com/3LN7jzZ.png") 184 240 200 216 stretch;
  border-image-width: 69px 90px 75px 81px;
  border-image-outset: 26px 80px 50px 6px;
}
#main form.inbox li.comment {
  background-image: linear-gradient(#fbe8c69e,#fbe8c69e),url("https://i.imgur.com/1ZrSlHK.jpeg");
}
#main form.inbox li.comment:nth-child(even) {
  background-image: linear-gradient(#fbe8c69e,#fbe8c69e),url("https://i.imgur.com/hT5828s.jpeg");
}
#main form.inbox li.comment.unread {
  background-image: linear-gradient(#fbe8c69e,#fbe8c69e),url("https://i.imgur.com/TCF4qQn.jpeg");
}
#main form.inbox li.comment blockquote.userstuff {
  display: flow-root;
}
#main li.user.short.blurb {
  display: flow-root;
  padding: 1em 30px .9em;
}
#main li.user.short.blurb>.header,
#main li.user.short.blurb>blockquote {
  float: none;
  margin-left: 0;
}
#main li.own.blurb,
#main li.picture.blurb {
  background-image: linear-gradient(#fbe8c6b8,#fbe8c6b8),url("https://i.imgur.com/TCF4qQn.jpeg");
}
#main ol.bookmark:has(>li.user.short)>li {
  background-image: linear-gradient(#fbe8c69e,#fbe8c69e),url("https://i.imgur.com/TCF4qQn.jpeg");
}
#main ol.bookmark:has(>li.user.short)>li:nth-child(3n+2) {
  background-image: linear-gradient(#fbe8c69e,#fbe8c69e),url("https://i.imgur.com/1ZrSlHK.jpeg");
}
#main ol.bookmark:has(>li.user.short)>li:nth-child(3n) {
  background-image: linear-gradient(#fbe8c69e,#fbe8c69e),url("https://i.imgur.com/hT5828s.jpeg");
}
#main .bookmark ul.meta,
#main .bookmark .user .meta {
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif;
  font-size: .95em;
  line-height: 1.6;
}
#main#main>.navigation>ul.actions,
#main#main>ul.actions,
#main#main>ol.year,
#main#main div.work>ul.actions,
#main#main .listbox>ul.actions,
#main#main .header>ul.actions,
#main#main>.actions>ul.actions,
#main#main>.home>ul.actions,
#main#main #feedback>ul.actions {
  column-gap: 0;
}
#main#main>.navigation>ul.actions>li,
#main#main>ul.actions>li,
#main#main>ol.year>li,
#main#main div.work>ul.actions>li,
#main#main .listbox>ul.actions>li,
#main#main .header>ul.actions>li,
#main#main>.actions>ul.actions>li,
#main#main>.home>ul.actions>li,
#main#main #feedback>ul.actions>li {
  margin: 0 3px 24px 0;
}
#main#main>.navigation>ul.actions>li>a,
#main#main>.navigation>ul.actions>li>button,
#main#main>.navigation>ul.actions>li>form button,
#main#main>.navigation>ul.actions>li>form input[type="submit"],
#main#main>ul.actions>li>a,
#main#main>ul.actions>li>button,
#main#main>ul.actions>li>form button,
#main#main>ul.actions>li>form input[type="submit"],
#main#main>ol.year>li>a,
#main#main>ol.year>li>button,
#main#main>ol.year>li>form button,
#main#main>ol.year>li>form input[type="submit"],
#main#main div.work>ul.actions>li>a,
#main#main div.work>ul.actions>li>button,
#main#main div.work>ul.actions>li>form button,
#main#main div.work>ul.actions>li>form input[type="submit"],
#main#main .listbox>ul.actions>li>a,
#main#main .listbox>ul.actions>li>button,
#main#main .listbox>ul.actions>li>form button,
#main#main .listbox>ul.actions>li>form input[type="submit"],
#main#main .header>ul.actions>li>a,
#main#main .header>ul.actions>li>button,
#main#main .header>ul.actions>li>form button,
#main#main .header>ul.actions>li>form input[type="submit"],
#main#main>.actions>ul.actions>li>a,
#main#main>.actions>ul.actions>li>button,
#main#main>.actions>ul.actions>li>form button,
#main#main>.actions>ul.actions>li>form input[type="submit"],
#main#main>.home>ul.actions>li>a,
#main#main>.home>ul.actions>li>button,
#main#main>.home>ul.actions>li>form button,
#main#main>.home>ul.actions>li>form input[type="submit"],
#main#main #feedback>ul.actions>li:not(:has(#kudo_submit))>a,
#main#main #feedback>ul.actions>li:not(:has(#kudo_submit))>button,
#main#main #feedback>ul.actions>li:not(:has(#kudo_submit))>form button,
#main#main #feedback>ul.actions>li:not(:has(#kudo_submit))>form input[type="submit"] {
  position: relative;
  display: block;
  box-sizing: border-box;
  width: auto;
  height: auto;
  margin: 0;
  padding: .38em .8em .44em;
  border: 1px solid #0000;
  border-image: url("https://i.imgur.com/WuqsPIU.png") 70 100 80 94 stretch;
  border-image-width: 26px 38px 30px 35px;
  border-image-outset: 10px 32px 20px 4px;
  background: #f4d6a4 url("https://i.imgur.com/1ZrSlHK.jpeg") -60px -90px;
  box-shadow: none;
  font-size: 1.15em;
  line-height: 1.2;
  white-space: nowrap;
  color: #2a1108;
  text-shadow: 0 1px 0 #fff3d6b3;
  transition: transform .5s ease;
}
#main#main>.navigation>ul.actions>li:nth-child(even)>a,
#main#main>ul.actions>li:nth-child(even)>a,
#main#main>ol.year>li:nth-child(even)>a,
#main#main div.work>ul.actions>li:nth-child(even)>a,
#main#main .listbox>ul.actions>li:nth-child(even)>a,
#main#main .header>ul.actions>li:nth-child(even)>a,
#main#main>.actions>ul.actions>li:nth-child(even)>a,
#main#main>.home>ul.actions>li:nth-child(even)>a,
#main#main #feedback>ul.actions>li:nth-child(even)>a {
  background-position: -300px -240px;
}
#main#main>.navigation>ul.actions>li>a:hover,
#main#main>.navigation>ul.actions>li>button:hover,
#main#main>.navigation>ul.actions>li>form button:hover,
#main#main>.navigation>ul.actions>li>form input[type="submit"]:hover,
#main#main>ul.actions>li>a:hover,
#main#main>ul.actions>li>button:hover,
#main#main>ul.actions>li>form button:hover,
#main#main>ul.actions>li>form input[type="submit"]:hover,
#main#main>ol.year>li>a:hover,
#main#main>ol.year>li>button:hover,
#main#main>ol.year>li>form button:hover,
#main#main>ol.year>li>form input[type="submit"]:hover,
#main#main div.work>ul.actions>li>a:hover,
#main#main div.work>ul.actions>li>button:hover,
#main#main div.work>ul.actions>li>form button:hover,
#main#main div.work>ul.actions>li>form input[type="submit"]:hover,
#main#main .listbox>ul.actions>li>a:hover,
#main#main .listbox>ul.actions>li>button:hover,
#main#main .listbox>ul.actions>li>form button:hover,
#main#main .listbox>ul.actions>li>form input[type="submit"]:hover,
#main#main .header>ul.actions>li>a:hover,
#main#main .header>ul.actions>li>button:hover,
#main#main .header>ul.actions>li>form button:hover,
#main#main .header>ul.actions>li>form input[type="submit"]:hover,
#main#main>.actions>ul.actions>li>a:hover,
#main#main>.actions>ul.actions>li>button:hover,
#main#main>.actions>ul.actions>li>form button:hover,
#main#main>.actions>ul.actions>li>form input[type="submit"]:hover,
#main#main>.home>ul.actions>li>a:hover,
#main#main>.home>ul.actions>li>button:hover,
#main#main>.home>ul.actions>li>form button:hover,
#main#main>.home>ul.actions>li>form input[type="submit"]:hover,
#main#main #feedback>ul.actions>li:not(:has(#kudo_submit))>a:hover,
#main#main #feedback>ul.actions>li:not(:has(#kudo_submit))>button:hover,
#main#main #feedback>ul.actions>li:not(:has(#kudo_submit))>form button:hover,
#main#main #feedback>ul.actions>li:not(:has(#kudo_submit))>form input[type="submit"]:hover,
#main#main>.navigation>ul.actions>li>a:focus-visible,
#main#main>ul.actions>li>a:focus-visible,
#main#main>ol.year>li>a:focus-visible,
#main#main div.work>ul.actions>li>a:focus-visible,
#main#main .listbox>ul.actions>li>a:focus-visible,
#main#main .header>ul.actions>li>a:focus-visible,
#main#main>.actions>ul.actions>li>a:focus-visible,
#main#main>.home>ul.actions>li>a:focus-visible,
#main#main #feedback>ul.actions>li:not(:has(#kudo_submit))>a:focus-visible {
  z-index: 3;
  border: 1px solid #0000;
  border-image: url("https://i.imgur.com/WuqsPIU.png") 70 100 80 94 stretch;
  border-image-width: 26px 38px 30px 35px;
  border-image-outset: 10px 32px 20px 4px;
  color: #b3240c;
  transform: translate(-7px,7px);
}
#main#main ul.work.navigation>li.next>a,
#main#main ul.work.navigation>li.previous>a,
#main#main #feedback>ul.actions>li:not(:has(#kudo_submit))>a[href*="workskin"],
#main#main ul.work.navigation>li.next>a:hover,
#main#main ul.work.navigation>li.previous>a:hover,
#main#main #feedback>ul.actions>li:not(:has(#kudo_submit))>a[href*="workskin"]:hover {
  border: 1px solid #0000;
  border-image: url("https://i.imgur.com/ZOThjqq.png") 70 100 80 94 stretch;
  border-image-width: 26px 38px 30px 35px;
  border-image-outset: 10px 32px 20px 4px;
  background: #d63a1c url("https://i.imgur.com/M84iUYD.jpeg");
  color: #fff0d2;
  text-shadow: 0 -1px 0 #7a1504;
}
#main#main>.navigation>ul.actions>li>span.current,
#main#main>ul.actions>li>span.current,
#main#main>ol.year>li>span.current,
#main#main div.work>ul.actions>li>span.current,
#main#main .listbox>ul.actions>li>span.current,
#main#main .header>ul.actions>li>span.current,
#main#main>.actions>ul.actions>li>span.current,
#main#main>.home>ul.actions>li>span.current,
#main#main #feedback>ul.actions>li>span.current {
  display: block;
  margin: 0;
  padding: .38em .8em .44em;
  font-size: 1.15em;
  line-height: 1.2;
}
#main#main>.actions>ul.actions>li>h4.heading,
#main#main>.actions>ul.sorting>li>h4.heading {
  padding: .38em .8em .44em 0;
}
#main#main #feedback>ul.actions>li:not(:has(#kudo_submit)) {
  margin: 22px 3px 0 0;
}
#main .work.navigation .secondary:not(.hidden) {
  top: 100%;
  box-sizing: border-box;
  min-height: 78px;
  margin: 24px 0 0;
  padding: 12px 24px;
  column-gap: 14px;
  border: 1px solid #0000;
  border-image: url("https://i.imgur.com/Q9VzzPR.png") 184 240 200 216 stretch;
  border-image-width: 69px 90px 75px 81px;
  border-image-outset: 26px 80px 50px 6px;
  background: #38241c url("https://i.imgur.com/h99lxRy.jpeg");
}
#main#main .work.navigation .secondary li {
  flex: 0 0 auto;
  margin: 4px 0;
}
#main#main .work.navigation .secondary a,
#main#main .work.navigation .secondary input[type="submit"] {
  position: relative;
  margin: 3px 4px;
  padding: .25em .7em .3em;
  border: 1px solid #0000;
  border-image: url("https://i.imgur.com/WuqsPIU.png") 70 100 80 94 stretch;
  border-image-width: 16px 22px 18px 21px;
  border-image-outset: 6px 19px 12px 2px;
  background: #f4d6a4 url("https://i.imgur.com/TCF4qQn.jpeg");
  font-size: 1.05em;
  font-weight: 400;
  line-height: 1.25;
  color: #2a1108;
  text-shadow: none;
  transition: transform .45s ease;
}
#main#main .work.navigation .secondary a:hover,
#main#main .work.navigation .secondary a:focus-visible,
#main#main .work.navigation .secondary input[type="submit"]:hover,
#main#main .work.navigation .secondary input[type="submit"]:focus-visible {
  color: #b3240c;
  background: #f4d6a4 url("https://i.imgur.com/TCF4qQn.jpeg");
  transform: translate(-3px,3px);
}
#header .menu {
  width: 15.5em;
  padding: 26px 0 0;
  background: none;
  box-shadow: none;
}
#header .menu:before {
  content: "";
  position: absolute;
  z-index: 0;
  left: 44px;
  right: -52px;
  top: 40px;
  bottom: -34px;
  background: #0b030273;
  filter: blur(9px);
}
#header .menu li,
#header .menu li:last-child {
  position: relative;
  z-index: 1;
  box-sizing: border-box;
  border: 1px solid #0000;
  border-image: url("https://i.imgur.com/6yZvai9.png") 80 88 68 76 stretch;
  border-image-width: 30px 33px 14px 28px;
  border-image-outset: 24px 24px 2px 2px;
  background: #f4d6a4 url("https://i.imgur.com/TCF4qQn.jpeg") -30px -20px;
  transition: transform .45s ease;
}
#header .menu li:nth-child(even) {
  border-image: url("https://i.imgur.com/bMzpHw9.png") 80 88 68 76 stretch;
  border-image-width: 30px 33px 14px 28px;
  border-image-outset: 24px 24px 2px 2px;
  background: #f4d6a4 url("https://i.imgur.com/1ZrSlHK.jpeg") -90px -260px;
}
#header .menu li:nth-child(1) {
  z-index: 14;
}
#header .menu li:nth-child(2) {
  z-index: 13;
}
#header .menu li:nth-child(3) {
  z-index: 12;
}
#header .menu li:nth-child(4) {
  z-index: 11;
}
#header .menu li:nth-child(5) {
  z-index: 10;
}
#header .menu li:nth-child(6) {
  z-index: 9;
}
#header .menu li:nth-child(7) {
  z-index: 8;
}
#header .menu li:nth-child(8) {
  z-index: 7;
}
#header .menu li:nth-child(9) {
  z-index: 6;
}
#header .menu li:nth-child(10) {
  z-index: 5;
}
#header .menu li:nth-child(11) {
  z-index: 4;
}
#header .menu li:nth-child(12) {
  z-index: 3;
}
#header .menu li:nth-child(13) {
  z-index: 2;
}
#header .menu li:hover,
#header .menu li:focus-within {
  transform: translate(12px);
}
#header .dropdown .menu li a,
#header .primary .menu a,
#header .open .menu li a {
  padding: .5em .9em .55em;
  color: #2a1108;
  text-shadow: 0 1px 0 #fff3d6a6;
}
#header .dropdown .menu li a:hover,
#header .dropdown .menu li a:focus {
  background: none;
  color: #b3240c;
}
#main ol.thread>li {
  position: relative;
}
#main ol.thread>li:not(.comment) {
  margin: 0;
  padding: 0;
  background: none;
}
#main ol.thread .thread {
  margin: 0 0 0 7%;
}
#main ol.thread .thread .thread .thread {
  margin-left: 3%;
}
#main ol.thread>li.comment {
  margin-top: 0;
  margin-bottom: 0;
  border-image: url("https://i.imgur.com/7MoEFxg.png") 80 88 68 76 stretch;
  border-image-width: 30px 33px 26px 28px;
  border-image-outset: 24px 24px 2px 2px;
  box-shadow: 50px -8px 22px -12px #0b030273;
}
#main ol.thread ol.thread>li.comment {
  border-image: url("https://i.imgur.com/7BhuWsr.png") 80 88 68 76 stretch;
  border-image-width: 30px 33px 26px 28px;
  border-image-outset: 24px 24px 2px 2px;
}
#main ol.thread>li.comment.unreviewed {
  border-image: url("https://i.imgur.com/Q9VzzPR.png") 184 240 200 216 stretch;
  border-image-width: 69px 90px 75px 81px;
  border-image-outset: 26px 80px 50px 6px;
}
#outer :not(li)>ol.thread>li+li.comment {
  margin-top: 86px;
}
#outer :not(li)>ol.thread {
  padding: 44px 0 4.6em;
}
#outer :not(li)>ol.thread>li.comment:not(:has(+li>ol.thread)),
#outer :not(li)>ol.thread>li ol.thread>li.comment:last-child {
  box-shadow: 56px 34px 24px -6px #0b030273;
}
#outer :not(li)>ol.thread>li ol.thread>li:not(:last-child) li.comment:last-child {
  box-shadow: 50px -8px 22px -12px #0b030273;
}
#main ol.thread>li:nth-child(40n+1) {
  z-index: 40;
}
#main ol.thread>li:nth-child(40n+2) {
  z-index: 39;
}
#main ol.thread>li:nth-child(40n+3) {
  z-index: 38;
}
#main ol.thread>li:nth-child(40n+4) {
  z-index: 37;
}
#main ol.thread>li:nth-child(40n+5) {
  z-index: 36;
}
#main ol.thread>li:nth-child(40n+6) {
  z-index: 35;
}
#main ol.thread>li:nth-child(40n+7) {
  z-index: 34;
}
#main ol.thread>li:nth-child(40n+8) {
  z-index: 33;
}
#main ol.thread>li:nth-child(40n+9) {
  z-index: 32;
}
#main ol.thread>li:nth-child(40n+10) {
  z-index: 31;
}
#main ol.thread>li:nth-child(40n+11) {
  z-index: 30;
}
#main ol.thread>li:nth-child(40n+12) {
  z-index: 29;
}
#main ol.thread>li:nth-child(40n+13) {
  z-index: 28;
}
#main ol.thread>li:nth-child(40n+14) {
  z-index: 27;
}
#main ol.thread>li:nth-child(40n+15) {
  z-index: 26;
}
#main ol.thread>li:nth-child(40n+16) {
  z-index: 25;
}
#main ol.thread>li:nth-child(40n+17) {
  z-index: 24;
}
#main ol.thread>li:nth-child(40n+18) {
  z-index: 23;
}
#main ol.thread>li:nth-child(40n+19) {
  z-index: 22;
}
#main ol.thread>li:nth-child(40n+20) {
  z-index: 21;
}
#main ol.thread>li:nth-child(40n+21) {
  z-index: 20;
}
#main ol.thread>li:nth-child(40n+22) {
  z-index: 19;
}
#main ol.thread>li:nth-child(40n+23) {
  z-index: 18;
}
#main ol.thread>li:nth-child(40n+24) {
  z-index: 17;
}
#main ol.thread>li:nth-child(40n+25) {
  z-index: 16;
}
#main ol.thread>li:nth-child(40n+26) {
  z-index: 15;
}
#main ol.thread>li:nth-child(40n+27) {
  z-index: 14;
}
#main ol.thread>li:nth-child(40n+28) {
  z-index: 13;
}
#main ol.thread>li:nth-child(40n+29) {
  z-index: 12;
}
#main ol.thread>li:nth-child(40n+30) {
  z-index: 11;
}
#main ol.thread>li:nth-child(40n+31) {
  z-index: 10;
}
#main ol.thread>li:nth-child(40n+32) {
  z-index: 9;
}
#main ol.thread>li:nth-child(40n+33) {
  z-index: 8;
}
#main ol.thread>li:nth-child(40n+34) {
  z-index: 7;
}
#main ol.thread>li:nth-child(40n+35) {
  z-index: 6;
}
#main ol.thread>li:nth-child(40n+36) {
  z-index: 5;
}
#main ol.thread>li:nth-child(40n+37) {
  z-index: 4;
}
#main ol.thread>li:nth-child(40n+38) {
  z-index: 3;
}
#main ol.thread>li:nth-child(40n+39) {
  z-index: 2;
}
#main ol.thread>li:nth-child(40n+40) {
  z-index: 1;
}
#main.media-index {
  max-width: 1040px;
}
#main ul.media {
  align-items: flex-start;
  column-gap: 2%;
}
#main ul.media>li.medium {
  position: relative;
  z-index: 0;
  flex: 1 1 280px;
  max-width: 330px;
  margin: 46px 40px 3.8em 0;
  border: 1px solid #0000;
  border-image: url("https://i.imgur.com/CKDDyR4.png") 184 240 200 216 stretch;
  border-image-width: 69px 90px 75px 81px;
  border-image-outset: 26px 80px 50px 6px;
  background: none;
  box-shadow: none;
  overflow: visible;
}
#main ul.media>li.medium>h3.heading {
  position: relative;
  z-index: 9;
  margin: 0;
  padding: .55em .7em .6em;
  border: 1px solid #0000;
  border-image: url("https://i.imgur.com/t0Dc0be.png") 80 88 68 76 stretch;
  border-image-width: 30px 33px 26px 28px;
  border-image-outset: 24px 24px 2px 2px;
  background: #38241c url("https://i.imgur.com/h99lxRy.jpeg");
  -webkit-background-clip: border-box;
  background-clip: border-box;
  -webkit-text-fill-color: currentcolor;
  filter: none;
  font-size: 1.35em;
  text-shadow: none;
  color: #ffe6c2;
}
#main ul.media>li.medium>h3.heading a {
  border: 0;
  color: #ffe6c2;
}
#main ul.media>li.medium>h3.heading a:hover {
  color: #ffb494;
}
#main ul.media ol.index {
  margin: 0;
  padding: 0;
  border: 0;
  background: none;
  box-shadow: none;
}
#main#main ul.media ol.index>li {
  position: relative;
  z-index: 8;
  margin: 0;
  padding: .55em 1em .6em;
  border: 1px solid #0000;
  border-image: url("https://i.imgur.com/6yZvai9.png") 80 88 68 76 stretch;
  border-image-width: 30px 33px 18px 28px;
  border-image-outset: 24px 24px 2px 2px;
  background: #f4d6a4;
  background-image: linear-gradient(#fbe8c680,#fbe8c680),url("https://i.imgur.com/TCF4qQn.jpeg");
  transition: transform .5s ease;
}
#main#main ul.media ol.index>li:nth-child(even) {
  z-index: 7;
  left: 5px;
  background-image: linear-gradient(#fbe8c680,#fbe8c680),url("https://i.imgur.com/1ZrSlHK.jpeg");
}
#main#main ul.media ol.index>li:nth-child(3) {
  z-index: 6;
  left: -3px;
}
#main#main ul.media ol.index>li:nth-child(4) {
  z-index: 5;
}
#main#main ul.media ol.index>li:nth-child(5) {
  z-index: 4;
}
#main#main ul.media ol.index>li:hover {
  transform: translate(12px);
}
#main ul.media ol.index a {
  border: 0;
  font-weight: 700;
  color: #2a1108;
}
#main ul.media>li.medium>p.actions {
  position: absolute;
  right: -6px;
  top: 100%;
  margin: 16px 0 0;
}
#main.errors,
#main.errors.system {
  min-height: 420px;
  background: none;
}
#main.errors h2.heading {
  margin-bottom: .1em;
  font-size: 5.4em;
}
#main.errors h3.heading {
  font-size: 1.9em;
}
#main.errors p {
  font-weight: 700;
}
#main .splash .favorite>ul>li,
#main .splash .browse>ul>li {
  background: none;
}
#main .splash .favorite>ul>li:before,
#main .splash .browse>ul>li:before,
#dashboard>ul>li:before {
  content: "";
  display: block;
  position: absolute;
  z-index: 2;
  left: 0;
  right: 0;
  top: 0;
  height: 0;
  background: #ffeec9;
  background-image: linear-gradient(#fff0cd8c,#fff0cd8c),url("https://i.imgur.com/piXVGti.jpeg");
  background-size: auto,520px 40px;
  transform: skewX(-45deg);
  transform-origin: 0 100%;
  transition: left .5s ease,right .5s ease,height .5s ease;
}
#main .splash .favorite>ul>li>a,
#main .splash .browse>ul>li>a,
#dashboard>ul>li>a {
  position: relative;
  z-index: 1;
  transition: transform .5s ease,box-shadow .5s ease;
}
#main .splash .favorite>ul>li>a:after,
#main .splash .browse>ul>li>a:after {
  content: "";
  display: block;
  position: absolute;
  left: 100%;
  top: -1px;
  bottom: -1px;
  width: 0;
  margin-left: 1px;
  background: url("https://i.imgur.com/ei3Krw3.jpeg") 0 0 no-repeat;
  background-size: 22.5px 100%;
  transform: skewY(-45deg);
  transform-origin: 0 0;
  transition: width .5s ease;
}
#main .splash .favorite>ul>li:nth-child(5n)>a:after,
#main .splash .browse>ul>li:nth-child(5n)>a:after {
  background-image: url("https://i.imgur.com/idez0Mx.jpeg");
}
#main .splash .favorite>ul>li:nth-child(7n+3)>a:after,
#main .splash .browse>ul>li:nth-child(7n+3)>a:after {
  background-image: url("https://i.imgur.com/I6awJjJ.jpeg");
}
#main .splash .favorite>ul>li:nth-child(9n+6)>a:after,
#main .splash .browse>ul>li:nth-child(9n+6)>a:after {
  background-image: url("https://i.imgur.com/9rftuOP.jpeg");
}
#main .splash .favorite>ul>li:after,
#main .splash .browse>ul>li:after,
#dashboard>ul>li:after {
  transition: transform .5s ease;
}
#main .splash .favorite>ul>li:before,
#main .splash .browse>ul>li:before {
  box-sizing: border-box;
  padding: 0;
  background-image: linear-gradient(45deg,#c34c29 50%,#0000 50.5%),linear-gradient(#fff0cd8c,#fff0cd8c),url("https://i.imgur.com/piXVGti.jpeg");
  background-position: 100% 100%,0 0,0 0;
  background-repeat: no-repeat,repeat,repeat;
  background-size: 0 0,auto,520px 40px;
  background-origin: border-box;
  background-clip: border-box,content-box,content-box;
  transition: left .5s ease,padding-right .5s ease,height .5s ease,background-size .5s ease;
}
#main .splash .favorite>ul>li:nth-child(5n):before,
#main .splash .browse>ul>li:nth-child(5n):before {
  background-image: linear-gradient(45deg,#cd593b 50%,#0000 50.5%),linear-gradient(#fff8e6a6,#fff8e6a6),url("https://i.imgur.com/Oek7Xje.jpeg");
}
#main .splash .favorite>ul>li:nth-child(7n+3):before,
#main .splash .browse>ul>li:nth-child(7n+3):before {
  background-image: linear-gradient(45deg,#4d0c03 50%,#0000 50.5%),linear-gradient(#8a665259,#8a665259),url("https://i.imgur.com/h99lxRy.jpeg");
}
#main .splash .favorite>ul>li:nth-child(9n+6):before,
#main .splash .browse>ul>li:nth-child(9n+6):before {
  background-image: linear-gradient(45deg,#b70b00 50%,#0000 50.5%),linear-gradient(#ff7f5f66,#ff7f5f66),url("https://i.imgur.com/M84iUYD.jpeg");
}
#main .splash .favorite>ul>li>a,
#main .splash .browse>ul>li>a {
  overflow-x: visible;
  border-width: 0 1px;
  overflow-y: clip;
  transition: transform .5s ease,box-shadow .5s ease,z-index 0s linear .5s;
}
#main .splash .favorite>ul>li>a:after,
#main .splash .browse>ul>li>a:after {
  top: 0;
  bottom: 0;
}
#main .splash .favorite>ul>li:has(>a:hover)>a,
#main .splash .browse>ul>li:has(>a:hover)>a,
#main .splash .favorite>ul>li:has(>a:focus-visible)>a,
#main .splash .browse>ul>li:has(>a:focus-visible)>a {
  transition: transform .5s ease,box-shadow .5s ease,z-index 0s;
}
#main .splash .favorite>ul>li:nth-child(9n+4):before,
#main .splash .browse>ul>li:nth-child(9n+4):before,
#main .splash .favorite>ul>li:nth-child(9n+6):before,
#main .splash .browse>ul>li:nth-child(9n+6):before {
  left: -8px;
  right: 0;
  height: 8px;
  padding-right: 8px;
  background-size: 8px 8px,auto,520px 40px;
}
#main .splash .favorite>ul>li:nth-child(9n+4)>a,
#main .splash .browse>ul>li:nth-child(9n+4)>a,
#main .splash .favorite>ul>li:nth-child(9n+6)>a,
#main .splash .browse>ul>li:nth-child(9n+6)>a {
  z-index: 3;
  box-shadow: 0 10px 8px -5px #3a1206cc;
  transform: translate(-7px,7px);
}
#main .splash .favorite>ul>li:nth-child(9n+4)>a:after,
#main .splash .browse>ul>li:nth-child(9n+4)>a:after,
#main .splash .favorite>ul>li:nth-child(9n+6)>a:after,
#main .splash .browse>ul>li:nth-child(9n+6)>a:after {
  width: 7px;
}
#main .splash .favorite>ul>li:nth-child(9n+4):after,
#main .splash .browse>ul>li:nth-child(9n+4):after,
#main .splash .favorite>ul>li:nth-child(9n+6):after,
#main .splash .browse>ul>li:nth-child(9n+6):after {
  transform: translate(-7px,7px) skewY(-45deg);
}
#main .splash .favorite>ul>li:has(>a:hover):before,
#main .splash .browse>ul>li:has(>a:hover):before,
#main .splash .favorite>ul>li:has(>a:focus-visible):before,
#main .splash .browse>ul>li:has(>a:focus-visible):before {
  left: -8px;
  right: 0;
  height: 8px;
  padding-right: 8px;
  background-size: 8px 8px,auto,520px 40px;
}
#main .splash .favorite>ul>li:has(>a:hover)>a,
#main .splash .browse>ul>li:has(>a:hover)>a,
#main .splash .favorite>ul>li:has(>a:focus-visible)>a,
#main .splash .browse>ul>li:has(>a:focus-visible)>a {
  z-index: 3;
  box-shadow: 0 10px 8px -5px #3a1206cc;
  transform: translate(-7px,7px);
}
#main .splash .favorite>ul>li:has(>a:hover)>a:after,
#main .splash .browse>ul>li:has(>a:hover)>a:after,
#main .splash .favorite>ul>li:has(>a:focus-visible)>a:after,
#main .splash .browse>ul>li:has(>a:focus-visible)>a:after {
  width: 7px;
}
#main .splash .favorite>ul>li:has(>a:hover):after,
#main .splash .browse>ul>li:has(>a:hover):after,
#main .splash .favorite>ul>li:has(>a:focus-visible):after,
#main .splash .browse>ul>li:has(>a:focus-visible):after {
  transform: translate(-7px,7px) skewY(-45deg);
}
#main .splash .favorite>ul>li:nth-child(9n+6)>a,
#main .splash .browse>ul>li:nth-child(9n+6)>a,
#main .splash .favorite>ul>li:nth-child(9n+6):has(>a:hover)>a,
#main .splash .browse>ul>li:nth-child(9n+6):has(>a:hover)>a,
#main .splash .favorite>ul>li:nth-child(9n+6):has(>a:focus-visible)>a,
#main .splash .browse>ul>li:nth-child(9n+6):has(>a:focus-visible)>a {
  border: 0 solid #0000;
  border-width: 0 1px;
  border-image: none;
  background-origin: border-box;
  background-clip: border-box;
  box-shadow: inset 0 1px 0 #ff9d7f8c,inset 1px 0 0 #ff8f6f4d,inset 0 -2px 3px #7a120459,inset -2px 0 3px #7a120440,0 10px 8px -5px #3a1206cc;
}
#dashboard>ul>li>a,
#dashboard>ul>li>a:hover,
#dashboard>ul>li>a:focus {
  background: inherit;
  background-size: 100% 100%;
}
#dashboard>ul>li>a:after {
  content: "";
  display: block;
  position: absolute;
  left: 100%;
  bottom: 0;
  width: 0;
  height: 41px;
  background: url("https://i.imgur.com/El3VmDs.png") 0 100% no-repeat,url("https://i.imgur.com/El3VmDs.png") 0 100% no-repeat;
  background-size: 36px 64.5px;
  transition: width .5s ease;
}
#dashboard>ul>li>a {
  overflow: visible;
  transition: transform .5s ease,box-shadow .5s ease,z-index .5s linear;
}
#dashboard>ul>li:nth-child(even)>a:after {
  background-image: url("https://i.imgur.com/QokxDV2.png"),url("https://i.imgur.com/QokxDV2.png");
}
#dashboard>ul>li:has(>a:hover):before,
#dashboard>ul>li:has(>a:focus-visible):before {
  left: -7px;
  right: 7px;
  height: 7px;
}
#dashboard>ul>li:has(>a:hover)>a,
#dashboard>ul>li:has(>a:focus-visible)>a {
  z-index: 4;
  box-shadow: 0 11px 9px -5px #3a1206cc;
  transform: translate(-7px,7px);
  transition: transform .5s ease,box-shadow .5s ease;
}
#dashboard>ul>li:has(>a:hover)>a:after,
#dashboard>ul>li:has(>a:focus-visible)>a:after {
  width: 8px;
}
#dashboard>ul>li:not(:has(>.current)):after {
  box-sizing: border-box;
  width: 43px;
  margin-left: -7px;
  padding: 0 24px 0 0;
  background: url("https://i.imgur.com/El3VmDs.png") 7px 0 no-repeat,linear-gradient(135deg,#0000 8.9px,#1d0703 9.4px,#34120a 28.1px,#0000 28.6px) 7px 24px no-repeat,url("https://i.imgur.com/El3VmDs.png") 7px 0 no-repeat;
  background-size: 36px 64.5px,0 40.5px,36px 64.5px;
  background-origin: border-box;
  background-clip: content-box,border-box,border-box;
  transition: padding-right .5s ease,background-position .5s ease,background-size 0s linear .5s;
}
#dashboard>ul>li:nth-child(even):not(:has(>.current)):after {
  background-image: url("https://i.imgur.com/QokxDV2.png"),linear-gradient(135deg,#0000 8.9px,#1d0703 9.4px,#34120a 28.1px,#0000 28.6px),url("https://i.imgur.com/QokxDV2.png");
}
#dashboard>ul>li:has(>a:hover):not(:has(>.current)):after,
#dashboard>ul>li:has(>a:focus-visible):not(:has(>.current)):after {
  padding-right: 31px;
  background-position: 0 7px,7px 24px,7px 0;
  background-size: 36px 64.5px,12px 40.5px,36px 64.5px;
  transition: padding-right .5s ease,background-position .5s ease,background-size 0s;
}
#main ul.required-tags li {
  position: relative;
  left: 0;
  right: auto;
  top: 0;
  bottom: auto;
  z-index: 1;
}
#main ul.required-tags li:nth-child(2) {
  z-index: 2;
}
#main ul.required-tags li:nth-child(3) {
  z-index: 3;
}
#main ul.required-tags li:nth-child(4) {
  z-index: 4;
}
#main ul.required-tags li>a>span {
  transition: transform .5s ease;
}
#main ul.required-tags li>a:hover>span {
  transform: translate(-6px,6px);
}
#main ul.required-tags li:after {
  content: "";
  display: block;
  position: absolute;
  left: 0;
  top: 31px;
  width: 8px;
  height: 24px;
  opacity: 0;
  background: linear-gradient(90deg,#3a120699,#3a120600);
  transition: opacity .5s ease;
}
#main ul.required-tags li:has(>a:hover)+li:after {
  opacity: 1;
}
#header nav:last-of-type {
  padding: 0;
}
#header .primary {
  margin-left: -10px;
}
#header .primary:before {
  max-height: 20.35px;
  background-size: 742.5px 100%;
}
#header .primary>li:not(.search) {
  position: relative;
}
#header .primary>li:not(.search):before,
#header .primary>li:not(.search):after {
  content: "";
  display: block;
  position: absolute;
  z-index: 0;
  left: 0;
  right: 0;
  bottom: 100%;
  box-sizing: border-box;
  height: 2.7vw;
  max-height: 20.35px;
  background: #3a1509;
  transform: skewX(-45deg);
  transform-origin: 0 100%;
}
#header .primary>li:not(.search):after {
  border: 0 solid #8a5a3066;
  border-width: 0 0 0 1px;
  background: #f0d6a8 url("https://i.imgur.com/QAKaTlb.jpeg") -120px 0;
  background-size: 742.5px 100%;
  box-shadow: inset 1px 0 0 #fff3d63d;
  transition: transform .5s ease,z-index 0s linear .5s;
}
#header .primary>li:nth-child(even):not(.search):after {
  background-position: -610px 0;
}
#header .primary>li:has(+li.search):after {
  border-right-width: 1px;
}
#header .primary>li:not(.search)>a,
#header .primary>li:not(.search):hover>a,
#header .primary>li:not(.search).open>a,
#header .primary>li:not(.search)>a:hover,
#header .primary>li:not(.search)>a:focus {
  position: relative;
  z-index: 1;
  min-height: 57px;
  padding: 0 .72em .06em;
  border: 1px solid #0000;
  border-image: url("https://i.imgur.com/KLZWlSZ.png") 22 26 22 26 stretch;
  border-image-width: 8px 10px 8px 10px;
  border-image-outset: 0;
  background: #f4d6a4 url("https://i.imgur.com/TCF4qQn.jpeg") -45px -20px;
  box-shadow: inset 0 -3px 5px #7a481f59;
  color: #2a1108;
  text-shadow: 0 1px 0 #fff3d6a6;
  transition: transform .5s ease,box-shadow .5s ease;
}
#header .primary>li:nth-child(even):not(.search)>a,
#header .primary>li:nth-child(even):not(.search):hover>a,
#header .primary>li:nth-child(even):not(.search).open>a,
#header .primary>li:nth-child(even):not(.search)>a:hover,
#header .primary>li:nth-child(even):not(.search)>a:focus {
  background: #f4d6a4 url("https://i.imgur.com/1ZrSlHK.jpeg") -230px -315px;
}
#header .primary>li:nth-child(3):not(.search)>a,
#header .primary>li:nth-child(3):not(.search):hover>a {
  background: #f4d6a4 url("https://i.imgur.com/hT5828s.jpeg") -90px -157px;
}
#header .primary>li:not(.search)>a:after {
  content: "";
  display: block;
  position: absolute;
  left: 100%;
  top: -1px;
  bottom: -1px;
  width: 0;
  margin-left: 1px;
  background: #b04a26 url("https://i.imgur.com/ei3Krw3.jpeg") 0 0 no-repeat;
  background-size: 22.5px 100%;
  transform: skewY(-45deg);
  transform-origin: 0 0;
  transition: width .5s ease;
}
#header .primary>li:not(.search):hover>a,
#header .primary>li:not(.search).open>a,
#header .primary>li:not(.search):has(>a:focus-visible)>a {
  z-index: 3;
  color: #b3240c;
  box-shadow: inset 0 -3px 5px #7a481f59,0 9px 8px -5px #3a1206cc;
  transform: translate(-6px,6px);
}
#header .primary>li:not(.search):hover>a:after,
#header .primary>li:not(.search).open>a:after,
#header .primary>li:not(.search):has(>a:focus-visible)>a:after {
  width: 6px;
}
#header .primary>li:not(.search):hover:after,
#header .primary>li:not(.search).open:after,
#header .primary>li:not(.search):has(>a:focus-visible):after {
  transform: translate(-6px,6px) skewX(-45deg);
  z-index: 2;
  transition: transform .5s ease,z-index 0s;
  box-shadow: inset 1px 0 0 #fff3d63d,0 1px 0 #ecd3a2;
}
#header .primary>li.search {
  align-self: center;
}
#main .comment:has(>div.icon>span.anonymous)>h4.byline {
  font-weight: 700;
}
#main .comment:has(>div.icon>span.anonymous)>h4.byline>span {
  font-weight: 400;
}
#outer#outer .icon:has(>a>img.icon[src*="icon_user"]),
#outer#outer .icon:has(>img.icon[src*="icon_user"]),
#outer#outer .comment .icon>.visitor,
#outer#outer .comment .icon>.anonymous {
  background: #1f6b4b url("https://i.imgur.com/OhwwvL6.jpeg") 0 0 no-repeat;
  background-size: 300% 100%;
}
#outer#outer .comment .icon>.visitor {
  background-position: 50% 0;
}
#outer#outer .comment .icon>.anonymous {
  background-position: 100% 0;
}
#outer#outer .icon>a:has(>img.icon[src*="icon_user"]) {
  background: none;
}
#outer#outer .icon img.icon[src*="icon_user"] {
  opacity: 0;
}
#main .icon>a:before,
#header #greeting .icon>a:before {
  content: "";
  display: block;
  position: absolute;
  z-index: 2;
  left: 0;
  right: 0;
  top: 0;
  bottom: 0;
}
#main li.picture .header>.icon {
  left: 40px;
  top: 34px;
  width: 64px;
  height: 64px;
  box-shadow: none;
}
#main li.picture .header>.icon a,
#main li.picture .header>.icon img {
  width: 64px;
  height: 64px;
}
#main li.picture .header>.icon:after {
  content: "";
  display: block;
  position: absolute;
  left: -25%;
  top: -27.4%;
  width: 159.5%;
  height: 159.5%;
  background: url("https://i.imgur.com/Gy6yGyN.png") 0 0 no-repeat;
  background-size: 100% 100%;
}
#main li.picture>.header,
#main li.picture>.header~*:not(.landmark) {
  padding-left: 118px;
}
#main li.picture.blurb {
  box-sizing: border-box;
  min-height: 132px;
}
#outer #main li.picture.blurb>.header.module {
  max-width: none;
}
#main li.picture .header h4.heading {
  max-width: none;
  width: auto;
}
#main li.picture .header h4.heading>a:first-child {
  font-size: 1.64em;
}
#header h1.heading:before,
#header h1.heading:after {
  content: "";
  display: block;
  position: absolute;
  z-index: 4;
  left: auto;
  right: -8px;
  bottom: 0;
  visibility: visible;
  cursor: pointer;
  background: none;
  transition: visibility 0s linear 99999s;
}
#header h1.heading:before {
  width: 13.2vw;
  max-width: 177.1px;
  height: 17.07vw;
  max-height: 229.1px;
  aspect-ratio: auto;
  border-top-left-radius: 46% 18%;
  border-top-right-radius: 22% 64%;
  border-bottom-right-radius: 55% 35%;
  transform: translate(-166.6%,-40.4%) skewX(43.9deg);
}
#header h1.heading:after {
  width: 6.27vw;
  max-width: 84.2px;
  height: 6.94vw;
  max-height: 93.2px;
  transform: translateX(-234.8%);
}
#header h1.heading a:before {
  left: -1px;
  right: -1px;
  top: -1px;
  bottom: -1px;
  transition: visibility 0s linear .6s;
}
#header h1.heading:hover:not(:has(a:hover)) a:before {
  visibility: hidden;
  transition: visibility 0s;
}
#header h1.heading:hover:not(:has(a:hover)):before,
#header h1.heading:hover:not(:has(a:hover)):after {
  visibility: hidden;
  transition: visibility 0s;
}
#header .clear {
  position: absolute;
  z-index: 2;
  right: -8px;
  left: auto;
  top: 0;
  bottom: auto;
  display: flex;
  flex-direction: column;
  justify-content: flex-end;
  box-sizing: border-box;
  width: 56vw;
  max-width: 751.5px;
  height: 43vw;
  min-height: 256px;
  max-height: 324.5px;
  margin: 0;
  padding: 0;
  overflow: hidden;
  opacity: 1;
  font-family: monospace;
  font-size: 16px;
  font-style: normal;
  font-weight: 400;
  line-height: 20.625em;
  letter-spacing: 0;
  word-spacing: 0;
  text-align: left;
  text-indent: 0;
  text-transform: none;
}
#header .clear:before {
  content: "";
  display: block;
  visibility: visible;
  flex: none;
  box-sizing: border-box;
  width: 100%;
  height: 948.75em;
  margin: 0 0 -2784.375em;
  padding: 0;
  background-image: url("https://i.imgur.com/ubbmtYG.png"),
    url("https://i.imgur.com/06EmKX5.png"),
    url("https://i.imgur.com/06EmKX5.png"),
    url("https://i.imgur.com/06EmKX5.png"),
    url("https://i.imgur.com/06EmKX5.png"),
    url("https://i.imgur.com/06EmKX5.png"),
    url("https://i.imgur.com/06EmKX5.png"),
    url("https://i.imgur.com/06EmKX5.png"),
    url("https://i.imgur.com/06EmKX5.png"),
    url("https://i.imgur.com/06EmKX5.png"),
    url("https://i.imgur.com/06EmKX5.png"),
    url("https://i.imgur.com/06EmKX5.png"),
    url("https://i.imgur.com/06EmKX5.png"),
    url("https://i.imgur.com/06EmKX5.png"),
    url("https://i.imgur.com/06EmKX5.png"),
    url("https://i.imgur.com/06EmKX5.png"),
    url("https://i.imgur.com/IarhdRn.png"),
    url("https://i.imgur.com/IarhdRn.png"),
    url("https://i.imgur.com/IarhdRn.png"),
    url("https://i.imgur.com/IarhdRn.png"),
    url("https://i.imgur.com/IarhdRn.png"),
    url("https://i.imgur.com/IarhdRn.png"),
    url("https://i.imgur.com/IarhdRn.png"),
    url("https://i.imgur.com/IarhdRn.png"),
    url("https://i.imgur.com/IarhdRn.png"),
    url("https://i.imgur.com/IarhdRn.png"),
    url("https://i.imgur.com/IarhdRn.png"),
    url("https://i.imgur.com/IarhdRn.png"),
    url("https://i.imgur.com/IarhdRn.png"),
    url("https://i.imgur.com/IarhdRn.png"),
    url("https://i.imgur.com/IarhdRn.png"),
    url("https://i.imgur.com/LRRUAY7.png"),
    url("https://i.imgur.com/LRRUAY7.png"),
    url("https://i.imgur.com/LRRUAY7.png"),
    url("https://i.imgur.com/LRRUAY7.png"),
    url("https://i.imgur.com/LRRUAY7.png"),
    url("https://i.imgur.com/LRRUAY7.png"),
    url("https://i.imgur.com/LRRUAY7.png"),
    url("https://i.imgur.com/LRRUAY7.png"),
    url("https://i.imgur.com/LRRUAY7.png"),
    url("https://i.imgur.com/LRRUAY7.png"),
    url("https://i.imgur.com/LRRUAY7.png"),
    url("https://i.imgur.com/LRRUAY7.png"),
    url("https://i.imgur.com/LRRUAY7.png"),
    url("https://i.imgur.com/LRRUAY7.png"),
    url("https://i.imgur.com/qZ9p3ep.png"),
    url("https://i.imgur.com/06EmKX5.png"),
    url("https://i.imgur.com/IarhdRn.png"),
    url("https://i.imgur.com/IarhdRn.png"),
    url("https://i.imgur.com/IarhdRn.png"),
    url("https://i.imgur.com/LRRUAY7.png"),
    url("https://i.imgur.com/LRRUAY7.png"),
    url("https://i.imgur.com/LRRUAY7.png"),
    url("https://i.imgur.com/ubbmtYG.png"),
    url("https://i.imgur.com/ubbmtYG.png"),
    url("https://i.imgur.com/ubbmtYG.png");
  background-position: left -.05px bottom 928.125em,
    left 0 bottom 20.625em,
    left 7.1428571% bottom 41.25em,
    left 14.285714% bottom 61.875em,
    left 21.428571% bottom 82.5em,
    left 28.571429% bottom 103.125em,
    left 35.714286% bottom 123.75em,
    left 42.857143% bottom 144.375em,
    left 50% bottom 165em,
    left 57.142857% bottom 185.625em,
    left 64.285714% bottom 206.25em,
    left 71.428571% bottom 226.875em,
    left 78.571429% bottom 247.5em,
    left 85.714286% bottom 268.125em,
    left 92.857143% bottom 288.75em,
    left 100% bottom 309.375em,
    left 0 bottom 330em,
    left 7.1428571% bottom 350.625em,
    left 14.285714% bottom 371.25em,
    left 21.428571% bottom 391.875em,
    left 28.571429% bottom 412.5em,
    left 35.714286% bottom 433.125em,
    left 42.857143% bottom 453.75em,
    left 50% bottom 474.375em,
    left 57.142857% bottom 495em,
    left 64.285714% bottom 515.625em,
    left 71.428571% bottom 536.25em,
    left 78.571429% bottom 556.875em,
    left 85.714286% bottom 577.5em,
    left 92.857143% bottom 598.125em,
    left 100% bottom 618.75em,
    left 0 bottom 639.375em,
    left 7.1428571% bottom 660em,
    left 14.285714% bottom 680.625em,
    left 21.428571% bottom 701.25em,
    left 28.571429% bottom 721.875em,
    left 35.714286% bottom 742.5em,
    left 42.857143% bottom 763.125em,
    left 50% bottom 783.75em,
    left 57.142857% bottom 804.375em,
    left 64.285714% bottom 825em,
    left 71.428571% bottom 845.625em,
    left 78.571429% bottom 866.25em,
    left 85.714286% bottom 886.875em,
    left 92.857143% bottom 907.5em,
    left -.05px bottom 0,
    left -7.071% bottom 0,
    left -7.071% bottom 41.25em,
    left -7.071% bottom 82.5em,
    left -7.071% bottom 123.75em,
    left -7.071% bottom 350.625em,
    left -7.071% bottom 391.875em,
    left -7.071% bottom 433.125em,
    left -880% bottom 639.375em,
    left -880% bottom 701.25em,
    left -880% bottom 763.125em;
  background-size: 100.02% auto,1500% auto,1500% auto,1500% auto,1500% auto,1500% auto,1500% auto,1500% auto,1500% auto,1500% auto,1500% auto,1500% auto,1500% auto,1500% auto,1500% auto,1500% auto,1500% auto,1500% auto,1500% auto,1500% auto,1500% auto,1500% auto,1500% auto,1500% auto,1500% auto,1500% auto,1500% auto,1500% auto,1500% auto,1500% auto,1500% auto,1500% auto,1500% auto,1500% auto,1500% auto,1500% auto,1500% auto,1500% auto,1500% auto,1500% auto,1500% auto,1500% auto,1500% auto,1500% auto,1500% auto,100.02% auto,1500% auto,1500% auto,1500% auto,1500% auto,1500% auto,1500% auto,1500% auto,90% auto,90% auto,90% auto;
  background-repeat: no-repeat;
}
#header .clear:after {
  content: "0 00 0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000 0 000 0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000 0 0000 0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000 0 00000 0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000 0 000000 0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000 0 0000000 0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000 0 00000000 0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000 0 000000000 0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000 0 0000000000 0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000 0 00000000000 0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000 0 000000000000 0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000 0 0000000000000 0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000 0 00000000000000 0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000 0 000000000000000 0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000 0 0000000000000000 0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000 0 00000000000000000 0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000 0 000000000000000000 0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000 0 0000000000000000000 0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000 0 00000000000000000000 0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000 0 000000000000000000000 0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000 0 0000000000000000000000 0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000 0 00000000000000000000000 0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000 0 000000000000000000000000 0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000 0 0000000000000000000000000 0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000 0 00000000000000000000000000 0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000 0 000000000000000000000000000 0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000 0 0000000000000000000000000000 0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000 0 00000000000000000000000000000 0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000 0 000000000000000000000000000000 0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000 0 0000000000000000000000000000000 0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000 0 00000000000000000000000000000000 0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000 0 000000000000000000000000000000000 0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000 0 0000000000000000000000000000000000 0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000 0 000000000000000000000000000000000000 0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000 0 00000000000000000000000000000000000000 0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000 0 0000000000000000000000000000000000000000 0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000 0 000000000000000000000000000000000000000000 0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000 0 00000000000000000000000000000000000000000000 0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000 0 0000000000000000000000000000000000000000000000 0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000 0 000000000000000000000000000000000000000000000000 0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000 0 00000000000000000000000000000000000000000000000000 0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000 0 0000000000000000000000000000000000000000000000000000 0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000 0 000000000000000000000000000000000000000000000000000000 0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000 0 00000000000000000000000000000000000000000000000000000000 0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000 0 0000000000000000000000000000000000000000000000000000000000 0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000";
  display: block;
  visibility: hidden;
  flex: none;
  align-self: flex-start;
  box-sizing: border-box;
  width: 122ch;
  height: auto;
  margin: 0;
  padding: 0 0 0 2400ch;
  white-space: normal;
  word-break: normal;
  word-wrap: normal;
  transition: padding-left 0s linear 99999s,padding-right 2.5s linear;
}
#header h1.heading:hover:not(:has(a:hover))~.clear:after {
  padding: 0 60ch 0 0;
  transition: padding-left 100s linear -97.5s,padding-right 0s;
}
#outer#outer:has(ol.index>li.blurb:first-child[id$="31"]),
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="31"]):not(:has(#kudos_message.notice)),
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="31"]):not(:has(#kudos_message.notice)),
#outer#outer:has(ol.index>li.blurb:first-child[id$="77"]),
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="77"]):not(:has(#kudos_message.notice)),
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="77"]):not(:has(#kudos_message.notice)) {
  --bg: #109479;
  background-image: url("https://i.imgur.com/JReFw7p.png"),radial-gradient(circle at 14% -4%,#a9f5cf59 0%,#a9f5cf00 56%),linear-gradient(122deg,#01201a00 48%,#01201a66 100%);
  --ls: drop-shadow(0 -.015em 0 #ffe9c4) drop-shadow(.015em 0 0 #9a7748) drop-shadow(0 -.015em 0 #fbdfb3) drop-shadow(.015em 0 0 #80613a) drop-shadow(0 -.015em 0 #f3d2a0) drop-shadow(.015em 0 0 #684e2e) drop-shadow(.11em .13em .085em #02201aa6);
  --lb: drop-shadow(0 -.011em 0 #ffe9c4) drop-shadow(.011em 0 0 #9a7748) drop-shadow(0 -.011em 0 #fde3b9) drop-shadow(.011em 0 0 #8c6b41) drop-shadow(0 -.011em 0 #f9dbad) drop-shadow(.011em 0 0 #7e603a) drop-shadow(0 -.011em 0 #f5d3a1) drop-shadow(.011em 0 0 #715533) drop-shadow(0 -.011em 0 #f0cb96) drop-shadow(.011em 0 0 #644b2c) drop-shadow(.12em .13em .08em #02201aa6);
}
#outer#outer:has(ol.index>li.blurb:first-child[id$="31"]) #header h1.heading:before,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="31"]):not(:has(#kudos_message.notice)) #header h1.heading:before,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="31"]):not(:has(#kudos_message.notice)) #header h1.heading:before,
#outer#outer:has(ol.index>li.blurb:first-child[id$="77"]) #header h1.heading:before,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="77"]):not(:has(#kudos_message.notice)) #header h1.heading:before,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="77"]):not(:has(#kudos_message.notice)) #header h1.heading:before {
  width: 49vw;
  max-width: 657px;
  background-image: url("https://i.imgur.com/t7QVeZw.png");
}
#outer#outer:has(ol.index>li.blurb:first-child[id$="31"]) #inner:before,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="31"]):not(:has(#kudos_message.notice)) #inner:before,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="31"]):not(:has(#kudos_message.notice)) #inner:before,
#outer#outer:has(ol.index>li.blurb:first-child[id$="77"]) #inner:before,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="77"]):not(:has(#kudos_message.notice)) #inner:before,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="77"]):not(:has(#kudos_message.notice)) #inner:before,
#outer#outer:has(ol.index>li.blurb:first-child[id$="31"]) #inner:after,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="31"]):not(:has(#kudos_message.notice)) #inner:after,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="31"]):not(:has(#kudos_message.notice)) #inner:after,
#outer#outer:has(ol.index>li.blurb:first-child[id$="77"]) #inner:after,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="77"]):not(:has(#kudos_message.notice)) #inner:after,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="77"]):not(:has(#kudos_message.notice)) #inner:after {
  opacity: 0;
  transform: translate(0,-1300px);
}
#outer#outer:has(ol.index>li.blurb:first-child[id$="31"]) #footer:before,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="31"]):not(:has(#kudos_message.notice)) #footer:before,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="31"]):not(:has(#kudos_message.notice)) #footer:before,
#outer#outer:has(ol.index>li.blurb:first-child[id$="77"]) #footer:before,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="77"]):not(:has(#kudos_message.notice)) #footer:before,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="77"]):not(:has(#kudos_message.notice)) #footer:before {
  opacity: 0;
  transform: translate(0,-900px);
}
#outer#outer:has(ol.index>li.blurb:first-child[id$="31"]) #inner,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="31"]):not(:has(#kudos_message.notice)) #inner,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="31"]):not(:has(#kudos_message.notice)) #inner,
#outer#outer:has(ol.index>li.blurb:first-child[id$="77"]) #inner,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="77"]):not(:has(#kudos_message.notice)) #inner,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="77"]):not(:has(#kudos_message.notice)) #inner {
  padding-bottom: 5em;
}
#outer#outer:has(ol.index>li.blurb:first-child[id$="31"]) #footer,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="31"]):not(:has(#kudos_message.notice)) #footer,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="31"]):not(:has(#kudos_message.notice)) #footer,
#outer#outer:has(ol.index>li.blurb:first-child[id$="77"]) #footer,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="77"]):not(:has(#kudos_message.notice)) #footer,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="77"]):not(:has(#kudos_message.notice)) #footer {
  background-size: 100% 22px,1700px 22px,100% 3px,100% 100%,auto;
  background-position: 0 0,50% 0,0 22px,0 0,0 0;
  padding-top: 26px;
}
#outer#outer:has(ol.index>li.blurb:first-child[id$="31"]) #main li.blurb,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="31"]):not(:has(#kudos_message.notice)) #main li.blurb,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="31"]):not(:has(#kudos_message.notice)) #main li.blurb,
#outer#outer:has(ol.index>li.blurb:first-child[id$="77"]) #main li.blurb,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="77"]):not(:has(#kudos_message.notice)) #main li.blurb,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="77"]):not(:has(#kudos_message.notice)) #main li.blurb,
#outer#outer:has(ol.index>li.blurb:first-child[id$="31"]) #main dl.work.meta,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="31"]):not(:has(#kudos_message.notice)) #main dl.work.meta,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="31"]):not(:has(#kudos_message.notice)) #main dl.work.meta,
#outer#outer:has(ol.index>li.blurb:first-child[id$="77"]) #main dl.work.meta,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="77"]):not(:has(#kudos_message.notice)) #main dl.work.meta,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="77"]):not(:has(#kudos_message.notice)) #main dl.work.meta,
#outer#outer:has(ol.index>li.blurb:first-child[id$="31"]) #main #kudos p.kudos:not(:has(a)),
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="31"]):not(:has(#kudos_message.notice)) #main #kudos p.kudos:not(:has(a)),
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="31"]):not(:has(#kudos_message.notice)) #main #kudos p.kudos:not(:has(a)),
#outer#outer:has(ol.index>li.blurb:first-child[id$="77"]) #main #kudos p.kudos:not(:has(a)),
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="77"]):not(:has(#kudos_message.notice)) #main #kudos p.kudos:not(:has(a)),
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="77"]):not(:has(#kudos_message.notice)) #main #kudos p.kudos:not(:has(a)) {
  border-image: url("https://i.imgur.com/XGUuXm2.png") 184 240 200 216 stretch;
  border-image-width: 69px 90px 75px 81px;
  border-image-outset: 26px 80px 50px 6px;
}
#outer#outer:has(ol.index>li.blurb:first-child[id$="31"]) #main ol.thread li.comment,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="31"]):not(:has(#kudos_message.notice)) #main ol.thread li.comment,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="31"]):not(:has(#kudos_message.notice)) #main ol.thread li.comment,
#outer#outer:has(ol.index>li.blurb:first-child[id$="77"]) #main ol.thread li.comment,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="77"]):not(:has(#kudos_message.notice)) #main ol.thread li.comment,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="77"]):not(:has(#kudos_message.notice)) #main ol.thread li.comment {
  border-image: url("https://i.imgur.com/37kckLm.png") 80 88 68 76 stretch;
  border-image-width: 30px 33px 26px 28px;
  border-image-outset: 24px 24px 2px 2px;
}
#outer#outer:has(ol.index>li.blurb:first-child[id$="31"]) #header .menu li,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="31"]):not(:has(#kudos_message.notice)) #header .menu li,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="31"]):not(:has(#kudos_message.notice)) #header .menu li,
#outer#outer:has(ol.index>li.blurb:first-child[id$="77"]) #header .menu li,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="77"]):not(:has(#kudos_message.notice)) #header .menu li,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="77"]):not(:has(#kudos_message.notice)) #header .menu li {
  border-image: url("https://i.imgur.com/37kckLm.png") 80 88 68 76 stretch;
  border-image-width: 30px 33px 14px 28px;
  border-image-outset: 24px 24px 2px 2px;
}
#outer#outer:has(ol.index>li.blurb:first-child[id$="31"]) #main ul.navigation>li>a,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="31"]):not(:has(#kudos_message.notice)) #main ul.navigation>li>a,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="31"]):not(:has(#kudos_message.notice)) #main ul.navigation>li>a,
#outer#outer:has(ol.index>li.blurb:first-child[id$="77"]) #main ul.navigation>li>a,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="77"]):not(:has(#kudos_message.notice)) #main ul.navigation>li>a,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="77"]):not(:has(#kudos_message.notice)) #main ul.navigation>li>a,
#outer#outer:has(ol.index>li.blurb:first-child[id$="31"]) #main ul.navigation>li>form input,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="31"]):not(:has(#kudos_message.notice)) #main ul.navigation>li>form input,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="31"]):not(:has(#kudos_message.notice)) #main ul.navigation>li>form input,
#outer#outer:has(ol.index>li.blurb:first-child[id$="77"]) #main ul.navigation>li>form input,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="77"]):not(:has(#kudos_message.notice)) #main ul.navigation>li>form input,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="77"]):not(:has(#kudos_message.notice)) #main ul.navigation>li>form input,
#outer#outer:has(ol.index>li.blurb:first-child[id$="31"]) #main ul.navigation>li>button,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="31"]):not(:has(#kudos_message.notice)) #main ul.navigation>li>button,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="31"]):not(:has(#kudos_message.notice)) #main ul.navigation>li>button,
#outer#outer:has(ol.index>li.blurb:first-child[id$="77"]) #main ul.navigation>li>button,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="77"]):not(:has(#kudos_message.notice)) #main ul.navigation>li>button,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="77"]):not(:has(#kudos_message.notice)) #main ul.navigation>li>button,
#outer#outer:has(ol.index>li.blurb:first-child[id$="31"]) #feedback>ul.actions>li>a,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="31"]):not(:has(#kudos_message.notice)) #feedback>ul.actions>li>a,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="31"]):not(:has(#kudos_message.notice)) #feedback>ul.actions>li>a,
#outer#outer:has(ol.index>li.blurb:first-child[id$="77"]) #feedback>ul.actions>li>a,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="77"]):not(:has(#kudos_message.notice)) #feedback>ul.actions>li>a,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="77"]):not(:has(#kudos_message.notice)) #feedback>ul.actions>li>a {
  border-image: url("https://i.imgur.com/Z90pHhr.png") 70 100 80 94 stretch;
  border-image-width: 26px 38px 30px 35px;
  border-image-outset: 10px 32px 20px 4px;
}
#outer#outer:has(ol.index>li.blurb:first-child[id$="31"]) #main li.chapter.next>a,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="31"]):not(:has(#kudos_message.notice)) #main li.chapter.next>a,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="31"]):not(:has(#kudos_message.notice)) #main li.chapter.next>a,
#outer#outer:has(ol.index>li.blurb:first-child[id$="77"]) #main li.chapter.next>a,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="77"]):not(:has(#kudos_message.notice)) #main li.chapter.next>a,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="77"]):not(:has(#kudos_message.notice)) #main li.chapter.next>a,
#outer#outer:has(ol.index>li.blurb:first-child[id$="31"]) #main li.chapter.previous>a,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="31"]):not(:has(#kudos_message.notice)) #main li.chapter.previous>a,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="31"]):not(:has(#kudos_message.notice)) #main li.chapter.previous>a,
#outer#outer:has(ol.index>li.blurb:first-child[id$="77"]) #main li.chapter.previous>a,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="77"]):not(:has(#kudos_message.notice)) #main li.chapter.previous>a,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="77"]):not(:has(#kudos_message.notice)) #main li.chapter.previous>a,
#outer#outer:has(ol.index>li.blurb:first-child[id$="31"]) #feedback>ul.actions>li>a[href*="workskin"],
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="31"]):not(:has(#kudos_message.notice)) #feedback>ul.actions>li>a[href*="workskin"],
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="31"]):not(:has(#kudos_message.notice)) #feedback>ul.actions>li>a[href*="workskin"],
#outer#outer:has(ol.index>li.blurb:first-child[id$="77"]) #feedback>ul.actions>li>a[href*="workskin"],
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="77"]):not(:has(#kudos_message.notice)) #feedback>ul.actions>li>a[href*="workskin"],
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="77"]):not(:has(#kudos_message.notice)) #feedback>ul.actions>li>a[href*="workskin"] {
  border-image: url("https://i.imgur.com/vM2O59h.png") 70 100 80 94 stretch;
  border-image-width: 26px 38px 30px 35px;
  border-image-outset: 10px 32px 20px 4px;
}
#outer#outer:has(ol.index>li.blurb:first-child[id$="31"]) #main #kudos p.kudos a,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="31"]):not(:has(#kudos_message.notice)) #main #kudos p.kudos a,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="31"]):not(:has(#kudos_message.notice)) #main #kudos p.kudos a,
#outer#outer:has(ol.index>li.blurb:first-child[id$="77"]) #main #kudos p.kudos a,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="77"]):not(:has(#kudos_message.notice)) #main #kudos p.kudos a,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="77"]):not(:has(#kudos_message.notice)) #main #kudos p.kudos a {
  border-image: url("https://i.imgur.com/Z90pHhr.png") 70 100 80 94 stretch;
  border-image-width: 16px 22px 18px 21px;
  border-image-outset: 6px 19px 12px 2px;
}
#outer#outer:has(ol.index>li.blurb:first-child[id$="31"]) #main #kudos #kudos_more_link,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="31"]):not(:has(#kudos_message.notice)) #main #kudos #kudos_more_link,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="31"]):not(:has(#kudos_message.notice)) #main #kudos #kudos_more_link,
#outer#outer:has(ol.index>li.blurb:first-child[id$="77"]) #main #kudos #kudos_more_link,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="77"]):not(:has(#kudos_message.notice)) #main #kudos #kudos_more_link,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="77"]):not(:has(#kudos_message.notice)) #main #kudos #kudos_more_link {
  border-image: url("https://i.imgur.com/vM2O59h.png") 70 100 80 94 stretch;
  border-image-width: 16px 22px 18px 21px;
  border-image-outset: 6px 19px 12px 2px;
}
#outer#outer:has(ol.index>li.blurb:first-child[id$="31"]) #main #kudos p.kudos:has(a):after,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="31"]):not(:has(#kudos_message.notice)) #main #kudos p.kudos:has(a):after,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="31"]):not(:has(#kudos_message.notice)) #main #kudos p.kudos:has(a):after,
#outer#outer:has(ol.index>li.blurb:first-child[id$="77"]) #main #kudos p.kudos:has(a):after,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="77"]):not(:has(#kudos_message.notice)) #main #kudos p.kudos:has(a):after,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="77"]):not(:has(#kudos_message.notice)) #main #kudos p.kudos:has(a):after {
  border-image: url("https://i.imgur.com/ZTQbJ7X.png") 0 344 0 240 fill stretch round;
  border-image-width: 0 186px 0 130px;
}
#outer#outer:has(ol.index>li.blurb:first-child[id$="31"]) #main li.own.work.blurb,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="31"]):not(:has(#kudos_message.notice)) #main li.own.work.blurb,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="31"]):not(:has(#kudos_message.notice)) #main li.own.work.blurb,
#outer#outer:has(ol.index>li.blurb:first-child[id$="77"]) #main li.own.work.blurb,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="77"]):not(:has(#kudos_message.notice)) #main li.own.work.blurb,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="77"]):not(:has(#kudos_message.notice)) #main li.own.work.blurb,
#outer#outer:has(ol.index>li.blurb:first-child[id$="31"]) #main li.blurb.mystery,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="31"]):not(:has(#kudos_message.notice)) #main li.blurb.mystery,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="31"]):not(:has(#kudos_message.notice)) #main li.blurb.mystery,
#outer#outer:has(ol.index>li.blurb:first-child[id$="77"]) #main li.blurb.mystery,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="77"]):not(:has(#kudos_message.notice)) #main li.blurb.mystery,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="77"]):not(:has(#kudos_message.notice)) #main li.blurb.mystery,
#outer#outer:has(ol.index>li.blurb:first-child[id$="31"]) #main form.filters,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="31"]):not(:has(#kudos_message.notice)) #main form.filters,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="31"]):not(:has(#kudos_message.notice)) #main form.filters,
#outer#outer:has(ol.index>li.blurb:first-child[id$="77"]) #main form.filters,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="77"]):not(:has(#kudos_message.notice)) #main form.filters,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="77"]):not(:has(#kudos_message.notice)) #main form.filters,
#outer#outer:has(ol.index>li.blurb:first-child[id$="31"]) #feedback #add_comment,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="31"]):not(:has(#kudos_message.notice)) #feedback #add_comment,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="31"]):not(:has(#kudos_message.notice)) #feedback #add_comment,
#outer#outer:has(ol.index>li.blurb:first-child[id$="77"]) #feedback #add_comment,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="77"]):not(:has(#kudos_message.notice)) #feedback #add_comment,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="77"]):not(:has(#kudos_message.notice)) #feedback #add_comment,
#outer#outer:has(ol.index>li.blurb:first-child[id$="31"]) #feedback #bookmark-form,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="31"]):not(:has(#kudos_message.notice)) #feedback #bookmark-form,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="31"]):not(:has(#kudos_message.notice)) #feedback #bookmark-form,
#outer#outer:has(ol.index>li.blurb:first-child[id$="77"]) #feedback #bookmark-form,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="77"]):not(:has(#kudos_message.notice)) #feedback #bookmark-form,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="77"]):not(:has(#kudos_message.notice)) #feedback #bookmark-form {
  border-image: url("https://i.imgur.com/ywOZLHC.png") 184 240 200 216 stretch;
  border-image-width: 69px 90px 75px 81px;
  border-image-outset: 26px 80px 50px 6px;
}
#outer#outer:has(ol.index>li.blurb:first-child[id$="31"]) #workskin,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="31"]):not(:has(#kudos_message.notice)) #workskin,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="31"]):not(:has(#kudos_message.notice)) #workskin,
#outer#outer:has(ol.index>li.blurb:first-child[id$="77"]) #workskin,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="77"]):not(:has(#kudos_message.notice)) #workskin,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="77"]):not(:has(#kudos_message.notice)) #workskin {
  border-image: url("https://i.imgur.com/QkNczZW.png") 184 240 200 216 stretch;
  border-image-width: 69px 90px 75px 81px;
  border-image-outset: 26px 80px 50px 6px;
}
#outer#outer:has(ol.index>li.blurb:first-child[id$="31"]) #main ol.pagination>li>a,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="31"]):not(:has(#kudos_message.notice)) #main ol.pagination>li>a,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="31"]):not(:has(#kudos_message.notice)) #main ol.pagination>li>a,
#outer#outer:has(ol.index>li.blurb:first-child[id$="77"]) #main ol.pagination>li>a,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="77"]):not(:has(#kudos_message.notice)) #main ol.pagination>li>a,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="77"]):not(:has(#kudos_message.notice)) #main ol.pagination>li>a,
#outer#outer:has(ol.index>li.blurb:first-child[id$="31"]) #main ol.pagination>li>.disabled,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="31"]):not(:has(#kudos_message.notice)) #main ol.pagination>li>.disabled,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="31"]):not(:has(#kudos_message.notice)) #main ol.pagination>li>.disabled,
#outer#outer:has(ol.index>li.blurb:first-child[id$="77"]) #main ol.pagination>li>.disabled,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="77"]):not(:has(#kudos_message.notice)) #main ol.pagination>li>.disabled,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="77"]):not(:has(#kudos_message.notice)) #main ol.pagination>li>.disabled {
  border-image: url("https://i.imgur.com/Z90pHhr.png") 70 100 80 94 stretch;
  border-image-width: 26px 38px 30px 35px;
  border-image-outset: 10px 32px 20px 4px;
}
#outer#outer:has(ol.index>li.blurb:first-child[id$="31"]) #main ol.pagination>li>.current,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="31"]):not(:has(#kudos_message.notice)) #main ol.pagination>li>.current,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="31"]):not(:has(#kudos_message.notice)) #main ol.pagination>li>.current,
#outer#outer:has(ol.index>li.blurb:first-child[id$="77"]) #main ol.pagination>li>.current,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="77"]):not(:has(#kudos_message.notice)) #main ol.pagination>li>.current,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="77"]):not(:has(#kudos_message.notice)) #main ol.pagination>li>.current,
#outer#outer:has(ol.index>li.blurb:first-child[id$="31"]) #main ul.actions>li>span.current,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="31"]):not(:has(#kudos_message.notice)) #main ul.actions>li>span.current,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="31"]):not(:has(#kudos_message.notice)) #main ul.actions>li>span.current,
#outer#outer:has(ol.index>li.blurb:first-child[id$="77"]) #main ul.actions>li>span.current,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="77"]):not(:has(#kudos_message.notice)) #main ul.actions>li>span.current,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="77"]):not(:has(#kudos_message.notice)) #main ul.actions>li>span.current,
#outer#outer:has(ol.index>li.blurb:first-child[id$="31"]) #main #chapters h3.title,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="31"]):not(:has(#kudos_message.notice)) #main #chapters h3.title,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="31"]):not(:has(#kudos_message.notice)) #main #chapters h3.title,
#outer#outer:has(ol.index>li.blurb:first-child[id$="77"]) #main #chapters h3.title,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="77"]):not(:has(#kudos_message.notice)) #main #chapters h3.title,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="77"]):not(:has(#kudos_message.notice)) #main #chapters h3.title,
#outer#outer:has(ol.index>li.blurb:first-child[id$="31"]) #main li.blurb ul.actions a,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="31"]):not(:has(#kudos_message.notice)) #main li.blurb ul.actions a,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="31"]):not(:has(#kudos_message.notice)) #main li.blurb ul.actions a,
#outer#outer:has(ol.index>li.blurb:first-child[id$="77"]) #main li.blurb ul.actions a,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="77"]):not(:has(#kudos_message.notice)) #main li.blurb ul.actions a,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="77"]):not(:has(#kudos_message.notice)) #main li.blurb ul.actions a,
#outer#outer:has(ol.index>li.blurb:first-child[id$="31"]) #main li.blurb ul.actions input,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="31"]):not(:has(#kudos_message.notice)) #main li.blurb ul.actions input,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="31"]):not(:has(#kudos_message.notice)) #main li.blurb ul.actions input,
#outer#outer:has(ol.index>li.blurb:first-child[id$="77"]) #main li.blurb ul.actions input,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="77"]):not(:has(#kudos_message.notice)) #main li.blurb ul.actions input,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="77"]):not(:has(#kudos_message.notice)) #main li.blurb ul.actions input {
  border-image: url("https://i.imgur.com/otqb7Dd.png") 70 100 80 94 stretch;
  border-image-width: 26px 38px 30px 35px;
  border-image-outset: 10px 32px 20px 4px;
}
#outer#outer:has(ol.index>li.blurb:first-child[id$="31"]) #chapters .userstuff blockquote,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="31"]):not(:has(#kudos_message.notice)) #chapters .userstuff blockquote,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="31"]):not(:has(#kudos_message.notice)) #chapters .userstuff blockquote,
#outer#outer:has(ol.index>li.blurb:first-child[id$="77"]) #chapters .userstuff blockquote,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="77"]):not(:has(#kudos_message.notice)) #chapters .userstuff blockquote,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="77"]):not(:has(#kudos_message.notice)) #chapters .userstuff blockquote,
#outer#outer:has(ol.index>li.blurb:first-child[id$="31"]) #main form.filters dd.submit input,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="31"]):not(:has(#kudos_message.notice)) #main form.filters dd.submit input,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="31"]):not(:has(#kudos_message.notice)) #main form.filters dd.submit input,
#outer#outer:has(ol.index>li.blurb:first-child[id$="77"]) #main form.filters dd.submit input,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="77"]):not(:has(#kudos_message.notice)) #main form.filters dd.submit input,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="77"]):not(:has(#kudos_message.notice)) #main form.filters dd.submit input,
#outer#outer:has(ol.index>li.blurb:first-child[id$="31"]) #main #add_comment p.submit input,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="31"]):not(:has(#kudos_message.notice)) #main #add_comment p.submit input,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="31"]):not(:has(#kudos_message.notice)) #main #add_comment p.submit input,
#outer#outer:has(ol.index>li.blurb:first-child[id$="77"]) #main #add_comment p.submit input,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="77"]):not(:has(#kudos_message.notice)) #main #add_comment p.submit input,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="77"]):not(:has(#kudos_message.notice)) #main #add_comment p.submit input {
  border-image: url("https://i.imgur.com/vM2O59h.png") 70 100 80 94 stretch;
  border-image-width: 26px 38px 30px 35px;
  border-image-outset: 10px 32px 20px 4px;
}
#outer#outer:has(ol.index>li.blurb:first-child[id$="31"]) #header #greeting .user>li>a,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="31"]):not(:has(#kudos_message.notice)) #header #greeting .user>li>a,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="31"]):not(:has(#kudos_message.notice)) #header #greeting .user>li>a,
#outer#outer:has(ol.index>li.blurb:first-child[id$="77"]) #header #greeting .user>li>a,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="77"]):not(:has(#kudos_message.notice)) #header #greeting .user>li>a,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="77"]):not(:has(#kudos_message.notice)) #header #greeting .user>li>a,
#outer#outer:has(ol.index>li.blurb:first-child[id$="31"]) #header #login .user>a,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="31"]):not(:has(#kudos_message.notice)) #header #login .user>a,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="31"]):not(:has(#kudos_message.notice)) #header #login .user>a,
#outer#outer:has(ol.index>li.blurb:first-child[id$="77"]) #header #login .user>a,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="77"]):not(:has(#kudos_message.notice)) #header #login .user>a,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="77"]):not(:has(#kudos_message.notice)) #header #login .user>a {
  border-image: url("https://i.imgur.com/Z90pHhr.png") 70 100 80 94 stretch;
  border-image-width: 16px 22px 18px 21px;
  border-image-outset: 6px 19px 12px 2px;
}
#outer#outer:has(ol.index>li.blurb:first-child[id$="31"]) #main form.filters .indicator:before,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="31"]):not(:has(#kudos_message.notice)) #main form.filters .indicator:before,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="31"]):not(:has(#kudos_message.notice)) #main form.filters .indicator:before,
#outer#outer:has(ol.index>li.blurb:first-child[id$="77"]) #main form.filters .indicator:before,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="77"]):not(:has(#kudos_message.notice)) #main form.filters .indicator:before,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="77"]):not(:has(#kudos_message.notice)) #main form.filters .indicator:before {
  border-image: url("https://i.imgur.com/Z90pHhr.png") 70 100 80 94 stretch;
  border-image-width: 7px 10px 8px 9px;
  border-image-outset: 3px 8px 5px 1px;
}
#outer#outer:has(ol.index>li.blurb:first-child[id$="31"]) #main #feedback>ul.actions>li:has(#kudo_submit),
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="31"]):not(:has(#kudos_message.notice)) #main #feedback>ul.actions>li:has(#kudo_submit),
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="31"]):not(:has(#kudos_message.notice)) #main #feedback>ul.actions>li:has(#kudo_submit),
#outer#outer:has(ol.index>li.blurb:first-child[id$="77"]) #main #feedback>ul.actions>li:has(#kudo_submit),
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="77"]):not(:has(#kudos_message.notice)) #main #feedback>ul.actions>li:has(#kudo_submit),
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="77"]):not(:has(#kudos_message.notice)) #main #feedback>ul.actions>li:has(#kudo_submit) {
  background-image: url("https://i.imgur.com/Y59GFDc.png");
}
#outer#outer:has(ol.index>li.blurb:first-child[id$="31"]) #main li.blurb h4.heading img[src*="lockblue"],
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="31"]):not(:has(#kudos_message.notice)) #main li.blurb h4.heading img[src*="lockblue"],
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="31"]):not(:has(#kudos_message.notice)) #main li.blurb h4.heading img[src*="lockblue"],
#outer#outer:has(ol.index>li.blurb:first-child[id$="77"]) #main li.blurb h4.heading img[src*="lockblue"],
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="77"]):not(:has(#kudos_message.notice)) #main li.blurb h4.heading img[src*="lockblue"],
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="77"]):not(:has(#kudos_message.notice)) #main li.blurb h4.heading img[src*="lockblue"],
#outer#outer:has(ol.index>li.blurb:first-child[id$="31"]) #workskin h2.title img[src*="lockblue"],
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="31"]):not(:has(#kudos_message.notice)) #workskin h2.title img[src*="lockblue"],
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="31"]):not(:has(#kudos_message.notice)) #workskin h2.title img[src*="lockblue"],
#outer#outer:has(ol.index>li.blurb:first-child[id$="77"]) #workskin h2.title img[src*="lockblue"],
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="77"]):not(:has(#kudos_message.notice)) #workskin h2.title img[src*="lockblue"],
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="77"]):not(:has(#kudos_message.notice)) #workskin h2.title img[src*="lockblue"] {
  background-image: url("https://i.imgur.com/eHpReXB.png");
}
#outer#outer:has(ol.index>li.blurb:first-child[id$="31"]) #main ul.required-tags li>a>span,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="31"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a>span,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="31"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a>span,
#outer#outer:has(ol.index>li.blurb:first-child[id$="77"]) #main ul.required-tags li>a>span,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="77"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a>span,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="77"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a>span,
#outer#outer:has(ol.index>li.blurb:first-child[id$="31"]) #main ul.required-tags li>a:hover>span,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="31"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a:hover>span,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="31"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a:hover>span,
#outer#outer:has(ol.index>li.blurb:first-child[id$="77"]) #main ul.required-tags li>a:hover>span,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="77"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a:hover>span,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="77"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a:hover>span {
  background-image: url("https://i.imgur.com/WLZohAF.png");
  background-size: 675px 193.5px;
}
#outer#outer:has(ol.index>li.blurb:first-child[id$="31"]) #main ul.required-tags li>a>span.rating-general-audience,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="31"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a>span.rating-general-audience,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="31"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a>span.rating-general-audience,
#outer#outer:has(ol.index>li.blurb:first-child[id$="77"]) #main ul.required-tags li>a>span.rating-general-audience,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="77"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a>span.rating-general-audience,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="77"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a>span.rating-general-audience,
#outer#outer:has(ol.index>li.blurb:first-child[id$="31"]) #main ul.required-tags li>a:hover>span.rating-general-audience,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="31"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a:hover>span.rating-general-audience,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="31"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a:hover>span.rating-general-audience,
#outer#outer:has(ol.index>li.blurb:first-child[id$="77"]) #main ul.required-tags li>a:hover>span.rating-general-audience,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="77"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a:hover>span.rating-general-audience,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="77"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a:hover>span.rating-general-audience {
  background-image: url("https://i.imgur.com/WLZohAF.png");
  background-size: 675px 193.5px;
  background-position: -0px -0px;
}
#outer#outer:has(ol.index>li.blurb:first-child[id$="31"]) #main ul.required-tags li>a>span.rating-teen,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="31"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a>span.rating-teen,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="31"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a>span.rating-teen,
#outer#outer:has(ol.index>li.blurb:first-child[id$="77"]) #main ul.required-tags li>a>span.rating-teen,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="77"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a>span.rating-teen,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="77"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a>span.rating-teen,
#outer#outer:has(ol.index>li.blurb:first-child[id$="31"]) #main ul.required-tags li>a:hover>span.rating-teen,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="31"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a:hover>span.rating-teen,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="31"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a:hover>span.rating-teen,
#outer#outer:has(ol.index>li.blurb:first-child[id$="77"]) #main ul.required-tags li>a:hover>span.rating-teen,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="77"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a:hover>span.rating-teen,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="77"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a:hover>span.rating-teen {
  background-image: url("https://i.imgur.com/WLZohAF.png");
  background-size: 675px 193.5px;
  background-position: -112.5px -0px;
}
#outer#outer:has(ol.index>li.blurb:first-child[id$="31"]) #main ul.required-tags li>a>span.rating-mature,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="31"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a>span.rating-mature,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="31"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a>span.rating-mature,
#outer#outer:has(ol.index>li.blurb:first-child[id$="77"]) #main ul.required-tags li>a>span.rating-mature,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="77"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a>span.rating-mature,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="77"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a>span.rating-mature,
#outer#outer:has(ol.index>li.blurb:first-child[id$="31"]) #main ul.required-tags li>a:hover>span.rating-mature,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="31"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a:hover>span.rating-mature,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="31"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a:hover>span.rating-mature,
#outer#outer:has(ol.index>li.blurb:first-child[id$="77"]) #main ul.required-tags li>a:hover>span.rating-mature,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="77"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a:hover>span.rating-mature,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="77"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a:hover>span.rating-mature {
  background-image: url("https://i.imgur.com/WLZohAF.png");
  background-size: 675px 193.5px;
  background-position: -225px -0px;
}
#outer#outer:has(ol.index>li.blurb:first-child[id$="31"]) #main ul.required-tags li>a>span.rating-explicit,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="31"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a>span.rating-explicit,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="31"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a>span.rating-explicit,
#outer#outer:has(ol.index>li.blurb:first-child[id$="77"]) #main ul.required-tags li>a>span.rating-explicit,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="77"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a>span.rating-explicit,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="77"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a>span.rating-explicit,
#outer#outer:has(ol.index>li.blurb:first-child[id$="31"]) #main ul.required-tags li>a:hover>span.rating-explicit,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="31"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a:hover>span.rating-explicit,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="31"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a:hover>span.rating-explicit,
#outer#outer:has(ol.index>li.blurb:first-child[id$="77"]) #main ul.required-tags li>a:hover>span.rating-explicit,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="77"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a:hover>span.rating-explicit,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="77"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a:hover>span.rating-explicit {
  background-image: url("https://i.imgur.com/WLZohAF.png");
  background-size: 675px 193.5px;
  background-position: -337.5px -0px;
}
#outer#outer:has(ol.index>li.blurb:first-child[id$="31"]) #main ul.required-tags li>a>span.rating-notrated,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="31"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a>span.rating-notrated,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="31"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a>span.rating-notrated,
#outer#outer:has(ol.index>li.blurb:first-child[id$="77"]) #main ul.required-tags li>a>span.rating-notrated,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="77"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a>span.rating-notrated,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="77"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a>span.rating-notrated,
#outer#outer:has(ol.index>li.blurb:first-child[id$="31"]) #main ul.required-tags li>a:hover>span.rating-notrated,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="31"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a:hover>span.rating-notrated,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="31"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a:hover>span.rating-notrated,
#outer#outer:has(ol.index>li.blurb:first-child[id$="77"]) #main ul.required-tags li>a:hover>span.rating-notrated,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="77"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a:hover>span.rating-notrated,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="77"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a:hover>span.rating-notrated {
  background-image: url("https://i.imgur.com/WLZohAF.png");
  background-size: 675px 193.5px;
  background-position: -450px -0px;
}
#outer#outer:has(ol.index>li.blurb:first-child[id$="31"]) #main ul.required-tags li>a>span.warning-no,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="31"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a>span.warning-no,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="31"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a>span.warning-no,
#outer#outer:has(ol.index>li.blurb:first-child[id$="77"]) #main ul.required-tags li>a>span.warning-no,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="77"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a>span.warning-no,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="77"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a>span.warning-no,
#outer#outer:has(ol.index>li.blurb:first-child[id$="31"]) #main ul.required-tags li>a:hover>span.warning-no,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="31"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a:hover>span.warning-no,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="31"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a:hover>span.warning-no,
#outer#outer:has(ol.index>li.blurb:first-child[id$="77"]) #main ul.required-tags li>a:hover>span.warning-no,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="77"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a:hover>span.warning-no,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="77"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a:hover>span.warning-no {
  background-image: url("https://i.imgur.com/WLZohAF.png");
  background-size: 675px 193.5px;
  background-position: -562.5px -0px;
}
#outer#outer:has(ol.index>li.blurb:first-child[id$="31"]) #main ul.required-tags li>a>span.warning-choosenotto,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="31"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a>span.warning-choosenotto,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="31"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a>span.warning-choosenotto,
#outer#outer:has(ol.index>li.blurb:first-child[id$="77"]) #main ul.required-tags li>a>span.warning-choosenotto,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="77"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a>span.warning-choosenotto,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="77"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a>span.warning-choosenotto,
#outer#outer:has(ol.index>li.blurb:first-child[id$="31"]) #main ul.required-tags li>a:hover>span.warning-choosenotto,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="31"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a:hover>span.warning-choosenotto,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="31"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a:hover>span.warning-choosenotto,
#outer#outer:has(ol.index>li.blurb:first-child[id$="77"]) #main ul.required-tags li>a:hover>span.warning-choosenotto,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="77"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a:hover>span.warning-choosenotto,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="77"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a:hover>span.warning-choosenotto {
  background-image: url("https://i.imgur.com/WLZohAF.png");
  background-size: 675px 193.5px;
  background-position: -0px -64.5px;
}
#outer#outer:has(ol.index>li.blurb:first-child[id$="31"]) #main ul.required-tags li>a>span.warning-yes,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="31"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a>span.warning-yes,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="31"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a>span.warning-yes,
#outer#outer:has(ol.index>li.blurb:first-child[id$="77"]) #main ul.required-tags li>a>span.warning-yes,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="77"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a>span.warning-yes,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="77"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a>span.warning-yes,
#outer#outer:has(ol.index>li.blurb:first-child[id$="31"]) #main ul.required-tags li>a:hover>span.warning-yes,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="31"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a:hover>span.warning-yes,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="31"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a:hover>span.warning-yes,
#outer#outer:has(ol.index>li.blurb:first-child[id$="77"]) #main ul.required-tags li>a:hover>span.warning-yes,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="77"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a:hover>span.warning-yes,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="77"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a:hover>span.warning-yes {
  background-image: url("https://i.imgur.com/WLZohAF.png");
  background-size: 675px 193.5px;
  background-position: -112.5px -64.5px;
}
#outer#outer:has(ol.index>li.blurb:first-child[id$="31"]) #main ul.required-tags li>a>span.category-gen,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="31"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a>span.category-gen,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="31"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a>span.category-gen,
#outer#outer:has(ol.index>li.blurb:first-child[id$="77"]) #main ul.required-tags li>a>span.category-gen,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="77"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a>span.category-gen,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="77"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a>span.category-gen,
#outer#outer:has(ol.index>li.blurb:first-child[id$="31"]) #main ul.required-tags li>a:hover>span.category-gen,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="31"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a:hover>span.category-gen,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="31"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a:hover>span.category-gen,
#outer#outer:has(ol.index>li.blurb:first-child[id$="77"]) #main ul.required-tags li>a:hover>span.category-gen,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="77"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a:hover>span.category-gen,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="77"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a:hover>span.category-gen {
  background-image: url("https://i.imgur.com/WLZohAF.png");
  background-size: 675px 193.5px;
  background-position: -225px -64.5px;
}
#outer#outer:has(ol.index>li.blurb:first-child[id$="31"]) #main ul.required-tags li>a>span.category-femslash,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="31"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a>span.category-femslash,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="31"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a>span.category-femslash,
#outer#outer:has(ol.index>li.blurb:first-child[id$="77"]) #main ul.required-tags li>a>span.category-femslash,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="77"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a>span.category-femslash,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="77"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a>span.category-femslash,
#outer#outer:has(ol.index>li.blurb:first-child[id$="31"]) #main ul.required-tags li>a:hover>span.category-femslash,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="31"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a:hover>span.category-femslash,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="31"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a:hover>span.category-femslash,
#outer#outer:has(ol.index>li.blurb:first-child[id$="77"]) #main ul.required-tags li>a:hover>span.category-femslash,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="77"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a:hover>span.category-femslash,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="77"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a:hover>span.category-femslash {
  background-image: url("https://i.imgur.com/WLZohAF.png");
  background-size: 675px 193.5px;
  background-position: -337.5px -64.5px;
}
#outer#outer:has(ol.index>li.blurb:first-child[id$="31"]) #main ul.required-tags li>a>span.category-het,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="31"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a>span.category-het,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="31"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a>span.category-het,
#outer#outer:has(ol.index>li.blurb:first-child[id$="77"]) #main ul.required-tags li>a>span.category-het,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="77"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a>span.category-het,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="77"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a>span.category-het,
#outer#outer:has(ol.index>li.blurb:first-child[id$="31"]) #main ul.required-tags li>a:hover>span.category-het,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="31"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a:hover>span.category-het,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="31"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a:hover>span.category-het,
#outer#outer:has(ol.index>li.blurb:first-child[id$="77"]) #main ul.required-tags li>a:hover>span.category-het,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="77"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a:hover>span.category-het,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="77"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a:hover>span.category-het {
  background-image: url("https://i.imgur.com/WLZohAF.png");
  background-size: 675px 193.5px;
  background-position: -450px -64.5px;
}
#outer#outer:has(ol.index>li.blurb:first-child[id$="31"]) #main ul.required-tags li>a>span.category-slash,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="31"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a>span.category-slash,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="31"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a>span.category-slash,
#outer#outer:has(ol.index>li.blurb:first-child[id$="77"]) #main ul.required-tags li>a>span.category-slash,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="77"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a>span.category-slash,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="77"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a>span.category-slash,
#outer#outer:has(ol.index>li.blurb:first-child[id$="31"]) #main ul.required-tags li>a:hover>span.category-slash,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="31"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a:hover>span.category-slash,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="31"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a:hover>span.category-slash,
#outer#outer:has(ol.index>li.blurb:first-child[id$="77"]) #main ul.required-tags li>a:hover>span.category-slash,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="77"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a:hover>span.category-slash,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="77"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a:hover>span.category-slash {
  background-image: url("https://i.imgur.com/WLZohAF.png");
  background-size: 675px 193.5px;
  background-position: -562.5px -64.5px;
}
#outer#outer:has(ol.index>li.blurb:first-child[id$="31"]) #main ul.required-tags li>a>span.category-multi,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="31"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a>span.category-multi,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="31"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a>span.category-multi,
#outer#outer:has(ol.index>li.blurb:first-child[id$="77"]) #main ul.required-tags li>a>span.category-multi,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="77"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a>span.category-multi,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="77"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a>span.category-multi,
#outer#outer:has(ol.index>li.blurb:first-child[id$="31"]) #main ul.required-tags li>a:hover>span.category-multi,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="31"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a:hover>span.category-multi,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="31"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a:hover>span.category-multi,
#outer#outer:has(ol.index>li.blurb:first-child[id$="77"]) #main ul.required-tags li>a:hover>span.category-multi,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="77"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a:hover>span.category-multi,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="77"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a:hover>span.category-multi {
  background-image: url("https://i.imgur.com/WLZohAF.png");
  background-size: 675px 193.5px;
  background-position: -0px -129px;
}
#outer#outer:has(ol.index>li.blurb:first-child[id$="31"]) #main ul.required-tags li>a>span.category-other,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="31"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a>span.category-other,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="31"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a>span.category-other,
#outer#outer:has(ol.index>li.blurb:first-child[id$="77"]) #main ul.required-tags li>a>span.category-other,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="77"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a>span.category-other,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="77"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a>span.category-other,
#outer#outer:has(ol.index>li.blurb:first-child[id$="31"]) #main ul.required-tags li>a:hover>span.category-other,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="31"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a:hover>span.category-other,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="31"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a:hover>span.category-other,
#outer#outer:has(ol.index>li.blurb:first-child[id$="77"]) #main ul.required-tags li>a:hover>span.category-other,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="77"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a:hover>span.category-other,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="77"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a:hover>span.category-other {
  background-image: url("https://i.imgur.com/WLZohAF.png");
  background-size: 675px 193.5px;
  background-position: -112.5px -129px;
}
#outer#outer:has(ol.index>li.blurb:first-child[id$="31"]) #main ul.required-tags li>a>span.category-none,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="31"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a>span.category-none,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="31"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a>span.category-none,
#outer#outer:has(ol.index>li.blurb:first-child[id$="77"]) #main ul.required-tags li>a>span.category-none,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="77"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a>span.category-none,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="77"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a>span.category-none,
#outer#outer:has(ol.index>li.blurb:first-child[id$="31"]) #main ul.required-tags li>a:hover>span.category-none,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="31"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a:hover>span.category-none,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="31"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a:hover>span.category-none,
#outer#outer:has(ol.index>li.blurb:first-child[id$="77"]) #main ul.required-tags li>a:hover>span.category-none,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="77"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a:hover>span.category-none,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="77"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a:hover>span.category-none {
  background-image: url("https://i.imgur.com/WLZohAF.png");
  background-size: 675px 193.5px;
  background-position: -225px -129px;
}
#outer#outer:has(ol.index>li.blurb:first-child[id$="31"]) #main ul.required-tags li>a>span.complete-yes,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="31"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a>span.complete-yes,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="31"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a>span.complete-yes,
#outer#outer:has(ol.index>li.blurb:first-child[id$="77"]) #main ul.required-tags li>a>span.complete-yes,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="77"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a>span.complete-yes,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="77"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a>span.complete-yes,
#outer#outer:has(ol.index>li.blurb:first-child[id$="31"]) #main ul.required-tags li>a:hover>span.complete-yes,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="31"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a:hover>span.complete-yes,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="31"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a:hover>span.complete-yes,
#outer#outer:has(ol.index>li.blurb:first-child[id$="77"]) #main ul.required-tags li>a:hover>span.complete-yes,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="77"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a:hover>span.complete-yes,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="77"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a:hover>span.complete-yes {
  background-image: url("https://i.imgur.com/WLZohAF.png");
  background-size: 675px 193.5px;
  background-position: -337.5px -129px;
}
#outer#outer:has(ol.index>li.blurb:first-child[id$="31"]) #main ul.required-tags li>a>span.complete-no,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="31"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a>span.complete-no,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="31"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a>span.complete-no,
#outer#outer:has(ol.index>li.blurb:first-child[id$="77"]) #main ul.required-tags li>a>span.complete-no,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="77"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a>span.complete-no,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="77"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a>span.complete-no,
#outer#outer:has(ol.index>li.blurb:first-child[id$="31"]) #main ul.required-tags li>a:hover>span.complete-no,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="31"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a:hover>span.complete-no,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="31"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a:hover>span.complete-no,
#outer#outer:has(ol.index>li.blurb:first-child[id$="77"]) #main ul.required-tags li>a:hover>span.complete-no,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="77"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a:hover>span.complete-no,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="77"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a:hover>span.complete-no {
  background-image: url("https://i.imgur.com/WLZohAF.png");
  background-size: 675px 193.5px;
  background-position: -450px -129px;
}
#outer#outer:has(ol.index>li.blurb:first-child[id$="31"]) #main ul.required-tags li>a>span.unknown,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="31"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a>span.unknown,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="31"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a>span.unknown,
#outer#outer:has(ol.index>li.blurb:first-child[id$="77"]) #main ul.required-tags li>a>span.unknown,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="77"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a>span.unknown,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="77"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a>span.unknown,
#outer#outer:has(ol.index>li.blurb:first-child[id$="31"]) #main ul.required-tags li>a:hover>span.unknown,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="31"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a:hover>span.unknown,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="31"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a:hover>span.unknown,
#outer#outer:has(ol.index>li.blurb:first-child[id$="77"]) #main ul.required-tags li>a:hover>span.unknown,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="77"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a:hover>span.unknown,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="77"]):not(:has(#kudos_message.notice)) #main ul.required-tags li>a:hover>span.unknown {
  background-image: url("https://i.imgur.com/WLZohAF.png");
  background-size: 675px 193.5px;
  background-position: -562.5px -129px;
}
#outer#outer:has(ol.index>li.blurb:first-child[id$="31"]) #header h1.heading:before,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="31"]):not(:has(#kudos_message.notice)) #header h1.heading:before,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="31"]):not(:has(#kudos_message.notice)) #header h1.heading:before,
#outer#outer:has(ol.index>li.blurb:first-child[id$="77"]) #header h1.heading:before,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="77"]):not(:has(#kudos_message.notice)) #header h1.heading:before,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="77"]):not(:has(#kudos_message.notice)) #header h1.heading:before,
#outer#outer:has(ol.index>li.blurb:first-child[id$="31"]) #header h1.heading:after,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="31"]):not(:has(#kudos_message.notice)) #header h1.heading:after,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="31"]):not(:has(#kudos_message.notice)) #header h1.heading:after,
#outer#outer:has(ol.index>li.blurb:first-child[id$="77"]) #header h1.heading:after,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="77"]):not(:has(#kudos_message.notice)) #header h1.heading:after,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="77"]):not(:has(#kudos_message.notice)) #header h1.heading:after {
  content: none;
}
#outer#outer:has(ol.index>li.blurb:first-child[id$="31"]) #header .clear,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="31"]):not(:has(#kudos_message.notice)) #header .clear,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="31"]):not(:has(#kudos_message.notice)) #header .clear,
#outer#outer:has(ol.index>li.blurb:first-child[id$="77"]) #header .clear,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="77"]):not(:has(#kudos_message.notice)) #header .clear,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="77"]):not(:has(#kudos_message.notice)) #header .clear {
  width: 49vw;
  max-width: 657px;
}
#outer#outer:has(ol.index>li.blurb:first-child[id$="31"]) #header .clear:before,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="31"]):not(:has(#kudos_message.notice)) #header .clear:before,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="31"]):not(:has(#kudos_message.notice)) #header .clear:before,
#outer#outer:has(ol.index>li.blurb:first-child[id$="77"]) #header .clear:before,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="77"]):not(:has(#kudos_message.notice)) #header .clear:before,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="77"]):not(:has(#kudos_message.notice)) #header .clear:before {
  height: 100%;
  margin: 0;
  background-image: url("https://i.imgur.com/t7QVeZw.png");
  background-position: left 0 bottom 0;
  background-size: 100% auto;
}
#outer#outer:has(ol.index>li.blurb:first-child[id$="31"]) #header .clear:after,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="31"]):not(:has(#kudos_message.notice)) #header .clear:after,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="31"]):not(:has(#kudos_message.notice)) #header .clear:after,
#outer#outer:has(ol.index>li.blurb:first-child[id$="77"]) #header .clear:after,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="77"]):not(:has(#kudos_message.notice)) #header .clear:after,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="77"]):not(:has(#kudos_message.notice)) #header .clear:after {
  content: none;
}
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="31"]):has(#kudos_message.notice) #header .clear:after,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="31"]):has(#kudos_message.notice) #header .clear:after,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="77"]):has(#kudos_message.notice) #header .clear:after,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="77"]):has(#kudos_message.notice) #header .clear:after {
  padding: 0;
  transition: none;
}
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="31"]):not(:has(#kudos_message.notice)) #inner:before,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="31"]):not(:has(#kudos_message.notice)) #inner:before,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="77"]):not(:has(#kudos_message.notice)) #inner:before,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="77"]):not(:has(#kudos_message.notice)) #inner:before,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="31"]):has(#kudos_message.notice) #inner:before,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="31"]):has(#kudos_message.notice) #inner:before,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="77"]):has(#kudos_message.notice) #inner:before,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="77"]):has(#kudos_message.notice) #inner:before,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="31"]):not(:has(#kudos_message.notice)) #inner:after,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="31"]):not(:has(#kudos_message.notice)) #inner:after,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="77"]):not(:has(#kudos_message.notice)) #inner:after,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="77"]):not(:has(#kudos_message.notice)) #inner:after,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="31"]):has(#kudos_message.notice) #inner:after,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="31"]):has(#kudos_message.notice) #inner:after,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="77"]):has(#kudos_message.notice) #inner:after,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="77"]):has(#kudos_message.notice) #inner:after {
  top: auto;
  bottom: 300px;
  max-height: 100%;
  background-position: 0 100%;
}
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="31"]):has(#kudos_message.notice),
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="31"]):has(#kudos_message.notice),
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="77"]):has(#kudos_message.notice),
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="77"]):has(#kudos_message.notice) {
  transition: background-color .8s ease;
}
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="31"]):has(#kudos_message.notice) #inner,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="31"]):has(#kudos_message.notice) #inner,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="77"]):has(#kudos_message.notice) #inner,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="77"]):has(#kudos_message.notice) #inner {
  transition: padding-bottom .9s ease;
}
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="31"]):has(#kudos_message.notice) #footer,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="31"]):has(#kudos_message.notice) #footer,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="77"]):has(#kudos_message.notice) #footer,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="77"]):has(#kudos_message.notice) #footer {
  transition: background-size .9s ease,background-position .9s ease;
}
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="31"]):has(#kudos_message.notice) #inner:before,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="31"]):has(#kudos_message.notice) #inner:before,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="77"]):has(#kudos_message.notice) #inner:before,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="77"]):has(#kudos_message.notice) #inner:before,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="31"]):has(#kudos_message.notice) #inner:after,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="31"]):has(#kudos_message.notice) #inner:after,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="77"]):has(#kudos_message.notice) #inner:after,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="77"]):has(#kudos_message.notice) #inner:after {
  transition: transform 2.4s ease-out .5s,opacity .1s linear .5s;
}
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="31"]):has(#kudos_message.notice) #footer:before,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="31"]):has(#kudos_message.notice) #footer:before,
#outer#outer:has(#chapters>div.chapter:first-of-type h3.title a[href$="77"]):has(#kudos_message.notice) #footer:before,
#outer#outer:not(:has(#chapters h3.title a)):has(#kudo_commentable_id[value$="77"]):has(#kudos_message.notice) #footer:before {
  transition: transform .8s ease-in 1.1s,opacity .1s linear 1.1s;
}