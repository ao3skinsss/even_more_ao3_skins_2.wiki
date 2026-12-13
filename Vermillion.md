```css

html {
  min-height: 100% !important;
  background: #0c0b0b !important;
  background-image: none !important;
}

body {
  background: #0c0b0b !important;
  background-image: none !important;
  color: #efe4d0 !important;
  font-family: "Space Grotesk","Helvetica Neue",Helvetica,Arial,sans-serif !important;
  font-size: 15px !important;
  line-height: 1.5 !important;
}

html,
body {
  overflow-x: hidden !important;
  max-width: 100% !important;
}

#outer,
#outer *,
#outer *:before,
#outer *:after,
#header,
#header *,
#footer,
#footer *,
#modal,
#modal *,
#tos_prompt,
#tos_prompt *,
.autocomplete .dropdown,
.autocomplete .dropdown * {
  border-radius: 0 !important;
  text-shadow: none !important;
  box-shadow: none !important;
}

#outer,
#outer.wrapper,
#inner,
#outer #inner,
#outer #inner.wrapper {
  float: none !important;
  width: auto !important;
}

#outer #footer,
#footer,
#outer #footer.region {
  float: none !important;
  width: auto !important;
  max-width: none !important;
}

#outer #footer ul,
#outer #footer > ul,
#outer #footer ul.navigation,
#outer #footer ul.menu {
  float: none !important;
  width: auto !important;
}

#outer #footer .module,
#outer #footer li.module,
#outer #footer ul.navigation > li {
  max-width: none !important;
  float: none !important;
}

#outer #main .index,
#outer #main ol.index,
#outer #main ul.index,
#outer #main .dashboard .index,
#outer #main.dashboard .index {
  float: none !important;
  width: auto !important;
}

#outer #main.filtered,
#outer #inner > #main.filtered {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: flex-start !important;
  justify-content: space-between !important;
}

#outer #main.filtered > * {
  flex: 0 0 100% !important;
  box-sizing: border-box !important;
  min-width: 0 !important;
}

#outer #main.filtered > .index,
#outer #main.filtered > ol.index,
#outer #main.filtered > ul.index {
  flex: 1 1 70% !important;
  float: none !important;
  width: auto !important;
}

#outer #main.filtered > form.filters,
#outer #main.filtered > #work-filters,
#outer #main.filtered > #bookmark-filters {
  flex: 0 0 26% !important;
  float: none !important;
  margin-left: 4% !important;
  order: 4 !important;
}

#outer #main.filtered > ol.pagination:first-of-type,
#outer #main.filtered > ul.pagination:first-of-type {
  order: 2 !important;
}

#outer #main.filtered > .index,
#outer #main.filtered > ol.index,
#outer #main.filtered > ul.index {
  order: 3 !important;
}

#outer #main.filtered > ol.pagination:not(:first-of-type),
#outer #main.filtered > ul.pagination:not(:first-of-type) {
  order: 5 !important;
}

#outer #main .wrapper,
#outer #main div.wrapper {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  box-shadow: none !important;
}

#outer,
#outer .wrapper,
#inner,
#outer #inner,
#outer .region,
#outer .group,
#outer .module,
#outer .index,
#outer .userstuff,
#outer .toggled,
#outer .dynamic,
#outer .expandable,
#outer .secondary,
#outer .own,
#outer .picture,
#outer .thread,
#outer .even,
#outer .odd,
#outer .hidden,
#outer .hideme,
#outer .landmark,
#outer .navigation,
#outer .splash,
#outer .system,
#outer .announcement,
#outer .userstuff blockquote,
#outer fieldset,
#outer form dl,
#outer form dl dt,
#outer form dl dd,
#outer li,
#outer dl,
#outer dd,
#outer dt,
#outer p,
#outer h1,
#outer h2,
#outer h3,
#outer h4,
#outer h5,
#outer h6 {
  background-image: none !important;
}

#outer,
#outer .wrapper,
#inner,
#outer #inner,
#outer .region,
#outer .group,
#outer .module,
#outer .index,
#outer .thread,
#outer .even,
#outer .odd,
#outer .toggled,
#outer .dynamic,
#outer .system,
#outer .own {
  background-color: transparent !important;
  border-color: rgba(229,184,92,.3) !important;
}

#outer #main .index li:nth-of-type(odd):not(.blurb),
#outer #main .index li:nth-of-type(even):not(.blurb),
#outer #main .listbox .index li:not(.blurb),
#outer #main dl.index dd:nth-of-type(even),
#outer #main dl.index dd:nth-of-type(odd),
#outer #main .statistics .index li:nth-of-type(even),
#outer #main .splash .favorite li:nth-of-type(odd) a,
#outer #main .splash li:nth-of-type(even),
#outer #main ol.thread li.even,
#outer #main ol.thread li.odd,
#outer #main ul.thread li.even,
#outer #main ul.thread li.odd,
#outer #main h4.viewed {
  background: transparent !important;
  background-image: none !important;
}

::selection {
  background: #ff4a33 !important;
  color: #0c0b0b !important;
}

a:focus-visible,
button:focus-visible,
input:focus-visible,
select:focus-visible,
textarea:focus-visible,
summary:focus-visible,
[tabindex]:focus-visible {
  outline: 2px solid #ff4a33 !important;
  outline-offset: 2px !important;
}

#outer #skiplinks,
#outer #header .landmark,
#outer #header p.landmark.skip,
#outer #dashboard .landmark,
#outer #dashboard .landmark.heading,
#outer #dashboard h3.landmark.heading,
#outer #dashboard h4.landmark.heading,
#outer #footer .landmark,
#outer #footer h4.landmark.heading {
  position: absolute !important;
  width: 1px !important;
  height: 1px !important;
  margin: -1px !important;
  padding: 0 !important;
  border: none !important;
  overflow: hidden !important;
  clip: rect(1px, 1px, 1px, 1px) !important;
  font-size: 0 !important;
  line-height: 0 !important;
}

#outer #main .landmark,
#outer #main h2.landmark,
#outer #main h3.landmark,
#outer #main h4.landmark,
#outer #main h5.landmark,
#outer #main h6.landmark,
#outer #main .landmark.heading,
#outer #main .userstuff .landmark,
#outer #main .userstuff h3.landmark,
#outer #main li.blurb .landmark,
#outer #main li.blurb > h6.landmark,
#outer #main .actions .landmark,
#outer #main form .landmark,
#outer #main label.landmark,
#outer #main dt.landmark,
#outer #main ul.landmark.skip {
  position: absolute !important;
  width: 1px !important;
  height: 1px !important;
  margin: -1px !important;
  padding: 0 !important;
  border: none !important;
  background: transparent !important;
  overflow: hidden !important;
  clip: rect(1px, 1px, 1px, 1px) !important;
  font-size: 0 !important;
  line-height: 0 !important;
  float: none !important;
  clear: none !important;
  opacity: 0 !important;
}

#outer #main img,
#outer #main table {
  max-width: 100% !important;
}

#outer #main pre,
#outer #main .userstuff pre {
  overflow-x: auto !important;
}

#outer #main .own,
#outer #main .draft,
#outer #main .unread,
#outer #main .child,
#outer #main .unwrangled,
#outer #main .unreviewed,
#outer #main li.unread,
#outer #main span.unread,
#outer #dashboard.own,
#outer #main .bookmark .own {
  opacity: 1 !important;
}

#outer #main .follow,
#outer #main.home .follow,
#outer #main .splash .follow,
#outer #main p.muted.notice,
#outer #main .notice.muted,
#outer p.muted.notice {
  display: none !important;
}

html body,
#outer,
#outer p,
#outer li,
#outer dt,
#outer dd,
#outer span,
#outer label,
#outer legend,
#outer caption,
#outer th,
#outer td,
#outer a,
#outer strong,
#outer em,
#outer input,
#outer textarea,
#outer select,
#outer button,
#outer optgroup,
#outer option {
  font-family: "Space Grotesk","Helvetica Neue",Helvetica,Arial,sans-serif !important;
}

h4,
h5,
h6,
.heading,
#outer h4,
#outer h5,
#outer h6 {
  color: #efe4d0 !important;
}

#outer a,
#outer a:link,
#outer a:visited,
#outer #main a,
#outer #main a:visited {
  color: #efe4d0 !important;
  text-decoration: none !important;
  border-bottom: none !important;
}

#outer a:hover,
#outer a:focus,
#outer #main a:hover,
#outer #main a:focus {
  color: #ff4a33 !important;
  text-decoration: underline !important;
  background: transparent !important;
}

#outer .secondary,
#outer .dropdown,
#outer .toggled form,
#outer .dynamic form,
#outer #main .secondary,
#outer #main .dropdown,
#outer #main .expandable.secondary,
#outer #header .secondary,
#outer #header .dropdown,
#outer #dashboard .secondary {
  color: #efe4d0 !important;
}

#outer .zk-label {
  font-family: "JetBrains Mono","SF Mono",Menlo,Consolas,"Courier New",monospace !important;
  font-size: 11px !important;
  letter-spacing: 0.14em !important;
  text-transform: uppercase !important;
}

#outer #header,
#outer #header.region,
#outer #header .primary,
#outer #header .user,
#outer #header .actions,
#outer #header .navigation,
#outer #header .search,
#outer #header .search:hover,
#outer #header .search:focus,
#outer #header #site_search,
#outer #header #site_search:hover,
#outer #header li,
#outer #header p,
#outer #header fieldset,
#outer #header form,
#outer #header .dropdown {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
}

#outer #header,
#outer #header.region {
  position: relative !important;
  z-index: 50 !important;
}

#outer #header ul.primary,
#outer #header ul.user,
#outer #header nav,
#outer #header h1.heading,
#outer #header li.search,
#outer #header #greeting,
#outer #header #login {
  box-sizing: border-box !important;
  max-width: 100% !important;
}

#outer #header .search .submit,
#outer #header .search span.submit,
#outer #header .search span.submit.actions,
#outer #header .search span.actions,
#outer #header #search .submit {
  display: flex !important;
  align-items: stretch !important;
  float: none !important;
  width: auto !important;
  height: auto !important;
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
  text-align: left !important;
}

#outer #header .search input.button,
#outer #header .search input[type="submit"],
#outer #header #search .button {
  display: block !important;
  width: auto !important;
  float: none !important;
}

#outer #header .search .tip,
#outer #header .search [role="tooltip"],
#outer #header #site_search_tooltip {
  display: none !important;
}

#outer #header h1.heading a img,
#outer #header img.logo,
#outer #header .logo,
#outer #header h1.heading sup,
#outer #header .heading sup {
  display: none !important;
}

#outer #header h1.heading a {
  background: none !important;
  background-image: none !important;
  text-indent: 0 !important;
  width: auto !important;
  height: auto !important;
}

#outer #header h1.heading a span {
  position: static !important;
  width: auto !important;
  height: auto !important;
  clip: auto !important;
  overflow: visible !important;
}

#outer #header ul.user,
#outer #header .user,
#outer #header #user_nav,
#outer #header #greeting {
  z-index: 30 !important;
  overflow: visible !important;
}

#outer #header ul.primary,
#outer #header .primary {
  z-index: 20 !important;
}

#outer #header li.dropdown,
#outer #header ul.user > li.dropdown,
#outer #header ul.primary > li.dropdown {
  position: relative !important;
}

#outer #header .menu,
#outer #header ul.menu,
#outer #header .dropdown .menu,
#outer #header #user_nav .menu,
#outer #header #small_login,
#outer #small_login {
  position: absolute !important;
  top: 100% !important;
  left: 0 !important;
  right: auto !important;
  bottom: auto !important;
  box-sizing: border-box !important;
  width: 16em !important;
  min-width: 0 !important;
  max-width: none !important;
  margin: 0 !important;
  padding: 0 !important;
  overflow: visible !important;
  z-index: 200 !important;
  background: #151313 !important;
  background-image: none !important;
  border: 1px solid rgba(229,184,92,.6) !important;
  box-shadow: 0 8px 24px rgba(0,0,0,.6) !important;
  text-align: left !important;
}

#outer #header ul.user > li.dropdown > .menu,
#outer #header #greeting li.dropdown > .menu {
  left: auto !important;
  right: 0 !important;
}

#outer #header .menu li,
#outer #header ul.menu li {
  display: block !important;
  float: none !important;
  background: transparent !important;
  border: none !important;
  border-bottom: 1px solid rgba(229,184,92,.3) !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #header .menu li:last-child,
#outer #header ul.menu li:last-child {
  border-bottom: none !important;
}

#outer #header .menu a,
#outer #header ul.menu a {
  display: block !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  color: #efe4d0 !important;
  font-weight: 700 !important;
  font-size: 11px !important;
  line-height: 1.5 !important;
  font-family: "JetBrains Mono","SF Mono",Menlo,Consolas,"Courier New",monospace !important;
  text-transform: uppercase !important;
  letter-spacing: .14em !important;
  padding: 0.6em 1.1em !important;
  text-decoration: none !important;
  white-space: nowrap !important;
}

#outer #header .menu a:hover,
#outer #header .menu a:focus,
#outer #header ul.menu a:hover,
#outer #header ul.menu a:focus {
  background: #ff4a33 !important;
  color: #0c0b0b !important;
  text-decoration: none !important;
}

#outer #header #small_login,
#outer #small_login {
  width: 18em !important;
  padding: 0.8em 1em !important;
}

#outer #header #small_login form,
#outer #header #small_login fieldset,
#outer #header #small_login dl,
#outer #header #small_login dt,
#outer #header #small_login dd,
#outer #header #small_login p {
  display: block !important;
  float: none !important;
  width: auto !important;
  margin: 0 0 0.5em !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
  color: #efe4d0 !important;
}

#outer #header #small_login label {
  color: #efe4d0 !important;
  font-weight: 700 !important;
  font-size: 11px !important;
  line-height: 1.5 !important;
  font-family: "JetBrains Mono","SF Mono",Menlo,Consolas,"Courier New",monospace !important;
  letter-spacing: .14em !important;
  text-transform: uppercase !important;
}

#outer #header #small_login input[type="text"],
#outer #header #small_login input[type="password"],
#outer #header #small_login input[type="email"] {
  display: block !important;
  box-sizing: border-box !important;
  width: 100% !important;
  background: #0c0b0b !important;
  border: 1px solid rgba(229,184,92,.6) !important;
  color: #efe4d0 !important;
  font-family: "Space Grotesk","Helvetica Neue",Helvetica,Arial,sans-serif !important;
  font-size: 14px !important;
  padding: 6px 8px !important;
  box-shadow: none !important;
}

#outer #header #small_login input[type="submit"] {
  background: #ff4a33 !important;
  border: 0 !important;
  box-shadow: none !important;
  color: #0c0b0b !important;
  font-weight: 700 !important;
  font-size: 11px !important;
  line-height: 1.3 !important;
  font-family: "JetBrains Mono","SF Mono",Menlo,Consolas,"Courier New",monospace !important;
  letter-spacing: .16em !important;
  text-transform: uppercase !important;
  padding: 8px 14px !important;
  transform: none !important;
  cursor: pointer !important;
}

#outer #header #small_login .submit,
#outer #header #small_login p.submit {
  text-align: left !important;
}

#outer #header #greeting .icon img,
#outer #header .user .icon img,
#outer #header p.icon img,
#outer #header p.icon,
#outer #header .user p.icon,
#outer #header #greeting p.icon,
#outer #header img.icon {
  display: none !important;
}

#outer #header .donate,
#outer #header .banner,
#outer #admin-banner,
#outer .admin-banner,
#outer #header #admin-banner {
  position: relative !important;
  z-index: 1 !important;
  box-sizing: border-box !important;
  background: #151313 !important;
  background-image: none !important;
  border: 1px solid rgba(229,184,92,.3) !important;
  border-left: 4px solid #ff4a33 !important;
  color: #efe4d0 !important;
  font-family: "Space Grotesk","Helvetica Neue",Helvetica,Arial,sans-serif !important;
  font-size: 13px !important;
  padding: 0.9em 1.3em !important;
  margin: 0 0 1em !important;
}

#outer #admin-banner a,
#outer .admin-banner a {
  color: #ff4a33 !important;
  text-decoration: underline !important;
}

#outer #dashboard:before,
#outer #dashboard:after {
  content: none !important;
  display: none !important;
}

#outer #dashboard,
#outer #dashboard.own,
#outer #dashboard.region.own,
#outer #dashboard.module,
#dashboard,
#dashboard.own {
  box-sizing: border-box !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  border-radius: 0 !important;
  float: left !important;
  width: 14em !important;
  margin: 24px 0 0 !important;
  padding: 0 !important;
}

#outer #main.dashboard,
#outer #dashboard ~ #main,
#outer #inner > #main.dashboard {
  float: none !important;
  width: auto !important;
  margin-left: 0 !important;
}

#outer #dashboard > ul,
#outer #dashboard > ul.navigation,
#outer #dashboard > ul.actions,
#outer #dashboard > ul.navigation.actions {
  box-sizing: border-box !important;
  width: auto !important;
  background: transparent !important;
  border: none !important;
  margin: 0 !important;
  padding: 0 !important;
  list-style: none !important;
  text-align: left !important;
}

#outer #dashboard > ul + ul:before,
#outer #dashboard > ul + h4 + ul:before,
#outer #dashboard > ul.navigation + h4.landmark + ul.navigation:before {
  content: "" !important;
  display: block !important;
  height: 0 !important;
  border-top: 1px solid rgba(229,184,92,.3) !important;
  margin: 10px 0 !important;
}

#outer #dashboard ul li,
#outer #dashboard ul.navigation li,
#outer #dashboard ul.navigation.actions li {
  position: relative !important;
  float: none !important;
  clear: none !important;
  box-sizing: border-box !important;
  background: transparent !important;
  border: none !important;
  margin: 0 !important;
  padding: 0 !important;
  max-width: 100% !important;
  min-width: 0 !important;
}

#outer #dashboard a,
#outer #dashboard li a,
#outer #dashboard .actions a,
#outer #dashboard .current,
#outer #dashboard span.current,
#outer #dashboard li.current,
#outer #dashboard .actions .current,
#outer #dashboard ul.navigation.actions > li.current,
#outer #dashboard ul.navigation > li.current,
#outer #dashboard ul.actions > li.current {
  display: block !important;
  box-sizing: border-box !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  box-shadow: none !important;
  color: #efe4d0 !important;
  font-family: "Space Grotesk","Helvetica Neue",Helvetica,Arial,sans-serif !important;
  font-weight: 600 !important;
  font-size: 13px !important;
  line-height: 1.3 !important;
  text-transform: none !important;
  text-decoration: none !important;
  white-space: normal !important;
  max-width: 100% !important;
  overflow-wrap: anywhere !important;
  padding: 5px 10px 5px 0 !important;
}

#outer #dashboard a:hover,
#outer #dashboard a:focus,
#outer #dashboard .actions a:hover {
  color: #ff4a33 !important;
  text-decoration: none !important;
}

#outer #dashboard .current,
#outer #dashboard span.current,
#outer #dashboard li.current,
#outer #dashboard .actions .current,
#outer #dashboard ul.navigation.actions > li.current,
#outer #dashboard ul.navigation > li.current,
#outer #dashboard ul.actions > li.current {
  color: #ff4a33 !important;
}

#outer #dashboard .current a,
#outer #dashboard span.current a,
#outer #dashboard li.current > a,
#outer #dashboard li.current > span {
  display: inline !important;
  background: transparent !important;
  color: inherit !important;
  padding: 0 !important;
  margin: 0 !important;
  border: none !important;
  box-shadow: none !important;
  font: inherit !important;
  letter-spacing: inherit !important;
}

#outer #dashboard .heading,
#outer #dashboard h3.heading,
#outer #dashboard h4.heading,
#outer #dashboard h5.heading {
  background: transparent !important;
  border: none !important;
  color: #b9ad98 !important;
  font-family: "JetBrains Mono","SF Mono",Menlo,Consolas,"Courier New",monospace !important;
  font-weight: 700 !important;
  font-size: 11px !important;
  letter-spacing: 0.14em !important;
  text-transform: uppercase !important;
  margin: 10px 0 4px !important;
  padding: 0 !important;
}

#outer #dashboard .secondary,
#outer #dashboard ul.secondary,
#outer #dashboard ul.expandable.secondary,
#outer #dashboard .dropdown .menu,
#outer #dashboard ul.menu,
#outer #dashboard li ul {
  position: static !important;
  width: auto !important;
  margin: 2px 0 6px 12px !important;
  border: none !important;
  border-left: 1px solid rgba(229,184,92,.3) !important;
  box-shadow: none !important;
  background: transparent !important;
  padding: 0 !important;
  text-align: left !important;
}

#outer #dashboard ul.secondary li,
#outer #dashboard ul.menu li,
#outer #dashboard li ul li {
  border: none !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #dashboard ul.secondary a,
#outer #dashboard ul.menu a,
#outer #dashboard li ul a {
  display: block !important;
  background: transparent !important;
  border: none !important;
  box-shadow: none !important;
  color: #b9ad98 !important;
  padding: 3px 0 3px 10px !important;
  font-weight: 400 !important;
  font-size: 12px !important;
  letter-spacing: 0 !important;
  text-transform: none !important;
}

#outer #dashboard ul.secondary a:hover,
#outer #dashboard ul.menu a:hover,
#outer #dashboard li ul a:hover {
  background: transparent !important;
  color: #ff4a33 !important;
}

#outer #main,
#outer #main.region,
#outer #inner > #main {
  display: flow-root !important;
  box-sizing: border-box !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  min-height: 0 !important;
  max-width: none !important;
  min-width: 0 !important;
  margin: 0 !important;
  padding: 28px 0 60px !important;
}

#outer #main h2.heading,
#outer #main h3.heading,
#outer #main h4.heading,
#outer #main h5.heading,
#outer #main h6.heading {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  color: #efe4d0 !important;
}

#outer #main h2:not(.landmark),
#outer #main h2.heading:not(.landmark),
#outer #main > h2.heading:not(.landmark),
#outer #main .wrapper > h2.heading:not(.landmark) {
  display: block !important;
}

#outer #main > h2.heading + ul.navigation,
#outer #main > h2.heading + ul.actions,
#outer #main > h2.heading + ul.navigation.actions,
#outer #main h2.heading + ul.navigation.actions {
  clear: both !important;
  margin-top: 0 !important;
}

#outer #main h2.heading a,
#outer #main h2.heading a.tag,
#outer #main h2.heading a:visited {
  background: none !important;
  border: none !important;
  font: inherit !important;
  letter-spacing: inherit !important;
  text-transform: inherit !important;
  color: inherit !important;
}

#outer #main > h2.heading:not(.landmark),
#outer #main > .wrapper > h2.heading:not(.landmark) {
  position: relative !important;
  clear: both !important;
  margin: 0 0 30px !important;
  padding: 0 !important;
  font-family: Unbounded,"Arial Black","Helvetica Neue",Arial,sans-serif !important;
  font-weight: 700 !important;
  font-size: 40px !important;
  line-height: 1 !important;
  letter-spacing: -.01em !important;
  text-transform: none !important;
  color: #efe4d0 !important;
  text-align: left !important;
  overflow-wrap: anywhere !important;
}

#outer #main > h2.heading:not(.landmark):before,
#outer #main > h2.heading:not(.landmark):after {
  content: none !important;
}

#outer #main h2.heading a:hover {
  color: #ff4a33 !important;
}

#outer #main h2.heading .action,
#outer #main h3.heading .action,
#outer #main .heading .action,
#outer #main .heading a.action {
  font-weight: 700 !important;
  font-size: 11px !important;
  line-height: 1.3 !important;
  font-family: "JetBrains Mono","SF Mono",Menlo,Consolas,"Courier New",monospace !important;
  letter-spacing: 0.14em !important;
  text-transform: uppercase !important;
  vertical-align: middle !important;
  margin-left: 0.8em !important;
}

#outer #main .preface .byline,
#outer #main .byline a,
#outer #main h4.byline a,
#outer #main h5.byline a,
#outer #main h6.byline a,
#outer #main .blurb h5.byline a,
#outer #main li.comment h4.byline a {
  font-size: inherit !important;
  font-weight: inherit !important;
  font-family: inherit !important;
  letter-spacing: inherit !important;
  text-transform: inherit !important;
  line-height: inherit !important;
}

#outer #main > h3.heading,
#outer #main > .wrapper > h3.heading,
#outer #main > h4.heading,
#outer #main .dashboard h3.heading {
  font-family: Unbounded,"Arial Black","Helvetica Neue",Arial,sans-serif !important;
  font-weight: 700 !important;
  font-size: 26px !important;
  line-height: 1.15 !important;
  letter-spacing: -.01em !important;
  text-transform: none !important;
  border-bottom: 1px solid rgba(229,184,92,.6) !important;
  padding-bottom: 0.4em !important;
  margin: 2em 0 1em !important;
}

#outer #main h5.heading:not(.landmark):not(.fandoms):not(.byline),
#outer #main h6.heading:not(.landmark) {
  font-family: "JetBrains Mono","SF Mono",Menlo,Consolas,"Courier New",monospace !important;
  font-weight: 700 !important;
  font-size: 11px !important;
  letter-spacing: 0.14em !important;
  text-transform: uppercase !important;
  color: #b9ad98 !important;
  margin: 1.2em 0 0.4em !important;
}

#outer #main .listbox,
#outer #main .user .listbox,
#outer #main .dashboard .listbox,
#outer #main li.listbox,
#outer #main .listbox.group {
  box-sizing: border-box !important;
  background: #151313 !important;
  border: 1px solid rgba(229,184,92,.3) !important;
  border-top: 3px solid #ff4a33 !important;
  box-shadow: none !important;
  margin: 0 0 1.6em !important;
  padding: 1.1em 1.4em 1.2em !important;
  float: none !important;
  width: auto !important;
}

#outer #main .listbox > .heading,
#outer #main .listbox .heading {
  background: none !important;
  background-image: none !important;
  border: none !important;
  border-bottom: 1px solid rgba(229,184,92,.3) !important;
  color: #efe4d0 !important;
  font-family: Unbounded,"Arial Black","Helvetica Neue",Arial,sans-serif !important;
  font-weight: 700 !important;
  font-size: 20px !important;
  letter-spacing: -.01em !important;
  text-transform: none !important;
  margin: 0 0 0.6em !important;
  padding: 0 0 0.5em !important;
}

#outer #main .listbox .heading a {
  color: #efe4d0 !important;
}

#outer #main .listbox .index,
#outer #main .listbox ul,
#outer #main .listbox ol {
  background: transparent !important;
  border: none !important;
  margin: 0 !important;
  padding: 0.4em 0 0 !important;
}

#outer #main .listbox .index li,
#outer #main .listbox ul li {
  background: transparent !important;
  border: none !important;
  margin: 0 !important;
  padding: 0.2em 0 !important;
  font-size: 0.95em !important;
}

#outer #main .listbox .index li a:hover {
  color: #ff4a33 !important;
  text-decoration: underline !important;
}

#outer #main .listbox .actions {
  background: transparent !important;
  border: none !important;
  padding: 0.6em 0 0 !important;
}

#outer #main ul.index,
#outer #main ol.index,
#outer #main dl.index {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  list-style: none !important;
}

#outer #main dl.index dt {
  font-family: "JetBrains Mono","SF Mono",Menlo,Consolas,"Courier New",monospace !important;
  font-weight: 700 !important;
  font-size: 11px !important;
  letter-spacing: 0.14em !important;
  text-transform: uppercase !important;
  color: #b9ad98 !important;
  margin-top: 0.8em !important;
}

#outer #main dl.index dd {
  background: transparent !important;
  border: none !important;
  border-bottom: 1px solid rgba(229,184,92,.3) !important;
  padding: 0 0 0.6em !important;
  margin: 0.2em 0 0.6em !important;
}

#outer #main ul.media.fandom.index li.medium,
#outer #main ul.fandom.index > li,
#outer #main ol.alphabet.fandom.index > li.letter {
  box-sizing: border-box !important;
}

#outer #main ul.media.fandom.index,
#outer #main ol.alphabet.fandom.index {
  display: flex !important;
  flex-wrap: wrap !important;
  column-gap: 1.2em !important;
}

#outer #main ul.media.fandom.index li.medium.listbox,
#outer #main ol.alphabet.fandom.index li.letter.listbox {
  flex: 1 1 18em !important;
  min-width: 0 !important;
  margin: 0 0 1.2em !important;
}

#outer #main .module,
#outer #main .primary.header,
#outer #main .primary.header.module {
  float: none !important;
  width: auto !important;
}

#outer #main .primary.header,
#outer #main .primary.header.module {
  display: flow-root !important;
  position: relative !important;
  background: transparent !important;
  border: none !important;
  border-bottom: 1px solid rgba(229,184,92,.6) !important;
  min-height: 64px !important;
  padding: 0 0 1.2em !important;
  margin: 0 0 1.6em !important;
}

#outer #main .primary.header p.icon {
  position: absolute !important;
  top: 0 !important;
  left: 0 !important;
  float: none !important;
  width: 64px !important;
  height: 64px !important;
  overflow: hidden !important;
  margin: 0 !important;
  padding: 0 !important;
  border: 1px solid rgba(229,184,92,.6) !important;
}

#outer #main .primary.header p.icon img {
  display: block !important;
  width: auto !important;
  height: auto !important;
  max-width: 64px !important;
  max-height: 64px !important;
  min-width: 0 !important;
  min-height: 0 !important;
  border: none !important;
}

#outer #main .primary.header .heading {
  margin: 0 0 0 84px !important;
  padding: 0 0 0.15em !important;
  min-height: 64px !important;
  font-family: Unbounded,"Arial Black","Helvetica Neue",Arial,sans-serif !important;
  font-weight: 700 !important;
  text-transform: none !important;
  letter-spacing: -.01em !important;
  overflow-wrap: anywhere !important;
}

#outer #main .icon,
#outer #main .index .icon,
#outer #main p.icon,
#outer #main div.icon {
  background: transparent !important;
  border-radius: 0 !important;
}

#outer #main .icon a,
#outer #main p.icon a,
#outer #main div.icon a {
  display: flex !important;
  align-items: center !important;
  justify-content: center !important;
  box-sizing: border-box !important;
  width: 100% !important;
  height: 100% !important;
  margin: 0 !important;
  padding: 0 !important;
  border: none !important;
  background: transparent !important;
  overflow: hidden !important;
}

#outer #main .icon img,
#outer #main p.icon img,
#outer #main div.icon img,
#outer #main .icon a img {
  display: block !important;
  box-sizing: border-box !important;
  width: auto !important;
  height: auto !important;
  min-width: 0 !important;
  min-height: 0 !important;
  max-width: 100% !important;
  max-height: 100% !important;
  margin: 0 auto !important;
  padding: 0 !important;
  border: none !important;
  border-radius: 0 !important;
}

#outer #main .icon,
#outer #main p.icon,
#outer #main div.icon,
#outer #main .index .icon,
#outer #main li.comment .icon,
#outer #main div.comment .icon,
#outer #main .inbox .icon,
#outer #main li.user.blurb .header .icon,
#outer #main li.pseud.blurb .header .icon,
#outer #main li.collection.blurb .header .icon,
#outer #main li.skin.blurb .header .icon,
#outer #main .icon a,
#outer #main .icon img {
  border-radius: 0 !important;
  overflow: hidden !important;
}

#outer #main li.blurb,
#outer #main .index li.blurb,
#outer #main ol.index > li.blurb,
#outer #main ul.index > li.blurb,
#outer #main li.blurb:nth-of-type(odd),
#outer #main li.blurb:nth-of-type(even),
#outer #main ul.series.index li.blurb,
#outer #main li.series.blurb {

  display: flow-root;
  position: relative !important;
  box-sizing: border-box !important;
  background-image: none !important;
  overflow: visible !important;
  max-width: 100% !important;
  box-shadow: none !important;
}

#outer #main li.blurb:before {
  content: none !important;
}

#outer #main li.blurb:after {
  content: "" !important;
  display: block !important;
  clear: both !important;
  height: 0 !important;
  visibility: hidden !important;
}

#outer #main li.blurb > * {
  box-sizing: border-box !important;
  min-width: 0 !important;
  max-width: 100% !important;
}

#outer #main li.blurb > p.status,
#outer #main li.blurb > p.caution.notice,
#outer #main li.blurb > p.notice {
  float: none !important;
  clear: both !important;
}

#outer #main li.blurb > h6.landmark,
#outer #main li.blurb > .landmark,
#outer #main li.blurb > h4.landmark,
#outer #main li.blurb > h5.landmark {
  position: absolute !important;
  width: 1px !important;
  height: 1px !important;
  overflow: hidden !important;
  clip: rect(1px, 1px, 1px, 1px) !important;
  margin: 0 !important;
  padding: 0 !important;
  border: none !important;
  background: transparent !important;
}

#outer #main li.blurb > .header,
#outer #main li.blurb > .header.module,
#outer #main li.work.blurb > .header,
#outer #main li.bookmark.blurb > .header,
#outer #main li.series.blurb > .header {
  display: flex !important;
  flex-direction: column !important;
  align-items: flex-start !important;
  position: static !important;
  background: transparent !important;
  border: none !important;
  margin: 0 !important;
  padding: 0 !important;
  min-height: 0 !important;
  float: none !important;
  clear: both !important;
  width: auto !important;
}

#outer #main li.blurb > .header .heading,
#outer #main li.blurb h4.heading,
#outer #main li.blurb h5.fandoms {
  margin-left: 0 !important;
  padding-left: 0 !important;
  background: transparent !important;
  border: none !important;
}

#outer #main li.blurb > .header > .datetime,
#outer #main li.work.blurb > .header .datetime,
#outer #main li.bookmark.blurb > .header .datetime,
#outer #main li.series.blurb > .header .datetime {
  display: block !important;
  position: static !important;
  float: none !important;
  order: -3 !important;
  box-sizing: border-box !important;
  width: auto !important;
  height: auto !important;
  padding: 0 !important;
  margin: 0 0 12px !important;
  border: none !important;
  background: none !important;
  text-align: left !important;
  font-family: "JetBrains Mono","SF Mono",Menlo,Consolas,"Courier New",monospace !important;
  font-weight: 400 !important;
  font-size: 11px !important;
  letter-spacing: 0.12em !important;
  line-height: 1.4 !important;
  text-transform: uppercase !important;
  color: #b9ad98 !important;
}

#outer #main .blurb .required-tags,
#outer #main .blurb .required-tags * {
  position: static !important;
  top: auto !important;
  right: auto !important;
  bottom: auto !important;
  left: auto !important;
  float: none !important;
  width: auto !important;
  height: auto !important;
  min-width: 0 !important;
  min-height: 0 !important;
  max-width: none !important;
  background: none !important;
  background-image: none !important;
  border: none !important;
  text-indent: 0 !important;
  overflow: visible !important;
  transform: none !important;
}

#outer #main li.blurb ul.required-tags,
#outer #main .blurb ul.required-tags,
#outer #main li.blurb .header ul.required-tags {
  display: flex !important;
  flex-wrap: wrap !important;
  order: -2 !important;
  margin: 0 0 12px !important;
  padding: 0 !important;
  list-style: none !important;
  line-height: 1 !important;
  white-space: normal !important;
}

#outer #main .blurb ul.required-tags li {
  display: block !important;
  margin: 0 8px 6px 0 !important;
  padding: 0 !important;
  line-height: 1 !important;
  vertical-align: top !important;
  border: none !important;
  background: transparent !important;
}

#outer #main .blurb ul.required-tags li a,
#outer #main .blurb ul.required-tags li a.symbol,
#outer #main .blurb ul.required-tags li a.question {
  display: block !important;
  margin: 0 !important;
  padding: 0 !important;
  border: none !important;
  background: none !important;
  text-decoration: none !important;
}

#outer #main .blurb ul.required-tags li:empty {
  display: none !important;
}

#outer #main .blurb .required-tags .text {
  position: absolute !important;
  width: 1px !important;
  height: 1px !important;
  overflow: hidden !important;
  clip: rect(1px, 1px, 1px, 1px) !important;
  white-space: nowrap !important;
}

#outer #main .blurb .required-tags .rating,
#outer #main .blurb .required-tags .warnings,
#outer #main .blurb .required-tags .category,
#outer #main .blurb .required-tags .iswip {
  display: inline-block !important;
  box-sizing: border-box !important;
  margin: 0 !important;
  padding: 3px 8px !important;
  border: 1px solid rgba(229,184,92,.6) !important;
  background: none !important;
  color: #efe4d0 !important;
  font-size: 0 !important;
  line-height: 1.2 !important;
  text-align: center !important;
  white-space: nowrap !important;
}

#outer #main .blurb .required-tags .rating:before,
#outer #main .blurb .required-tags .warnings:before,
#outer #main .blurb .required-tags .category:before,
#outer #main .blurb .required-tags .iswip:before {
  display: inline !important;
  font-family: "JetBrains Mono","SF Mono",Menlo,Consolas,"Courier New",monospace !important;
  font-style: normal !important;
  font-weight: 700 !important;
  font-size: 11px !important;
  line-height: 1.2 !important;
  letter-spacing: 0.12em !important;
  text-transform: uppercase !important;
  margin: 0 !important;
}

#outer #main .blurb .required-tags .rating-general-audience:before { content: "全" !important; }
#outer #main .blurb .required-tags .rating-teen:before { content: "青" !important; }
#outer #main .blurb .required-tags .rating-mature:before { content: "成" !important; }
#outer #main .blurb .required-tags .rating-explicit:before { content: "限" !important; }
#outer #main .blurb .required-tags .rating-notrated:before,
#outer #main .blurb .required-tags .rating-none:before { content: "未" !important; }
#outer #main .blurb .required-tags .warning-yes:before { content: "警" !important; }
#outer #main .blurb .required-tags .warning-no:before { content: "安" !important; }
#outer #main .blurb .required-tags .warning-choosenotto:before { content: "慎" !important; }
#outer #main .blurb .required-tags .category-femslash:before { content: "百" !important; }
#outer #main .blurb .required-tags .category-het:before { content: "言" !important; }
#outer #main .blurb .required-tags .category-slash:before { content: "耽" !important; }
#outer #main .blurb .required-tags .category-gen:before { content: "无" !important; }
#outer #main .blurb .required-tags .category-multi:before { content: "多" !important; }
#outer #main .blurb .required-tags .category-other:before { content: "另" !important; }
#outer #main .blurb .required-tags .category-none:before { content: "空" !important; }
#outer #main .blurb .required-tags .complete-yes:before { content: "完" !important; }
#outer #main .blurb .required-tags .complete-no:before { content: "连" !important; }
#outer #main .blurb .required-tags .external-work:before { content: "外" !important; }

#outer #main .blurb .required-tags .rating-general-audience:after { content: "General" !important; }
#outer #main .blurb .required-tags .rating-teen:after { content: "Teen" !important; }
#outer #main .blurb .required-tags .rating-mature:after { content: "Mature" !important; }
#outer #main .blurb .required-tags .rating-explicit:after { content: "Explicit" !important; }
#outer #main .blurb .required-tags .rating-notrated:after,
#outer #main .blurb .required-tags .rating-none:after { content: "Not rated" !important; }
#outer #main .blurb .required-tags .warning-yes:after { content: "Warnings" !important; }
#outer #main .blurb .required-tags .warning-no:after { content: "No warnings" !important; }
#outer #main .blurb .required-tags .warning-choosenotto:after { content: "Chose not to warn" !important; }
#outer #main .blurb .required-tags .category-femslash:after { content: "F/F" !important; }
#outer #main .blurb .required-tags .category-het:after { content: "F/M" !important; }
#outer #main .blurb .required-tags .category-slash:after { content: "M/M" !important; }
#outer #main .blurb .required-tags .category-gen:after { content: "Gen" !important; }
#outer #main .blurb .required-tags .category-multi:after { content: "Multi" !important; }
#outer #main .blurb .required-tags .category-other:after { content: "Other" !important; }
#outer #main .blurb .required-tags .category-none:after { content: "No category" !important; }
#outer #main .blurb .required-tags .complete-yes:after { content: "Complete" !important; }
#outer #main .blurb .required-tags .complete-no:after { content: "In progress" !important; }
#outer #main .blurb .required-tags .external-work:after { content: "External" !important; }

#outer #main .blurb .required-tags li a:hover span,
#outer #main .blurb .required-tags li a:focus span {
  color: #ff4a33 !important;
  border-color: #ff4a33 !important;
}

#outer #main li.blurb > .header h4.heading:not(.viewed),
#outer #main li.blurb > .header.module h4.heading:not(.viewed) {
  font-size: 0 !important;
  line-height: 0 !important;
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
}

#outer #main .blurb > .header h4.heading:not(.viewed) a:first-of-type {
  display: block !important;
  overflow-wrap: anywhere !important;
  word-break: normal !important;
  hyphens: none !important;
  margin: 0 0 10px !important;
  font-family: Unbounded,"Arial Black","Helvetica Neue",Arial,sans-serif !important;
  font-weight: 700 !important;
  font-size: 30px !important;
  line-height: 1.05 !important;
  letter-spacing: -.01em !important;
  text-transform: none !important;
  color: #efe4d0 !important;
  max-width: 20em !important;
}

#outer #main .blurb > .header h4.heading a:first-of-type:visited {
  color: #efe4d0 !important;
}

#outer #main .blurb > .header h4.heading a:first-of-type:hover {
  color: #ff4a33 !important;
  text-decoration: none !important;
}

#outer #main .blurb h4.heading a[rel="author"],
#outer #main .blurb h4.heading a:not(:first-of-type) {
  display: inline-block !important;
  font-family: "Space Grotesk","Helvetica Neue",Helvetica,Arial,sans-serif !important;
  font-weight: 700 !important;
  font-size: 13px !important;
  letter-spacing: 0 !important;
  text-transform: none !important;
  color: #ff4a33 !important;
  margin: 0 0.6em 0 0 !important;
}

#outer #main .blurb h4.heading a:first-of-type + a[rel="author"]:before {
  content: "by " !important;
  color: #b9ad98 !important;
  font-weight: 400 !important;
}

#outer #main .blurb h4.heading a[rel="author"] + a[rel="author"]:before {
  content: "+ " !important;
  color: #b9ad98 !important;
  font-weight: 400 !important;
}

#outer #main .blurb h4.heading a[href*="gifts"]:before {
  content: "for " !important;
  color: #b9ad98 !important;
  font-weight: 400 !important;
}

#outer #main .blurb h4.heading a[rel="author"]:hover {
  text-decoration: underline !important;
}

#outer #main .blurb h5.fandoms {
  background: transparent !important;
  border: none !important;
  padding: 0 !important;
  margin: 4px 0 0 !important;
  font-family: "JetBrains Mono","SF Mono",Menlo,Consolas,"Courier New",monospace !important;
  font-weight: 500 !important;
  font-size: 12px !important;
  letter-spacing: 0.08em !important;
  text-transform: uppercase !important;
  color: #e5b85c !important;
}

#outer #main .blurb h5.fandoms:before,
#outer #main .blurb h5.fandoms a + a:before,
#outer #main .blurb h5.fandoms a + a.tag:before {
  content: none !important;
}

#outer #main .blurb h5.fandoms a,
#outer #main .blurb h5.fandoms a.tag {
  font: inherit !important;
  letter-spacing: inherit !important;
  text-transform: inherit !important;
  color: #e5b85c !important;
  margin-right: 0.8em !important;
}

#outer #main .blurb h5.fandoms a:hover {
  color: #ff4a33 !important;
  text-decoration: underline !important;
}

#outer a.tag,
#outer a.tag:visited,
#outer #main .blurb .tags a,
#outer #main dl.meta .tags a,
#outer #main ul.tags a.tag {
  display: inline !important;
  background: none !important;
  background-image: none !important;
  border: none !important;
  padding: 0 !important;
  margin: 0 !important;
  text-decoration: none !important;
}

#outer #main li.blurb > ul.tags,
#outer #main li.blurb > ul.meta.tags,
#outer #main .blurb ul.tags.commas {
  display: block !important;
  background: transparent !important;
  border: none !important;
  margin: 12px 0 0 !important;
  padding: 0 !important;
  list-style: none !important;
  overflow-wrap: anywhere !important;
  font-family: "Space Grotesk","Helvetica Neue",Helvetica,Arial,sans-serif !important;
  font-size: 13.5px !important;
  line-height: 1.65 !important;
  color: #b9ad98 !important;
}

#outer #main .blurb .tags li,
#outer #main dl.meta dd ul.commas li,
#outer #main ul.tags.commas li {
  display: inline !important;
  background: transparent !important;
  border: none !important;
  padding: 0 !important;
  margin: 0 !important;
}

#outer #main .blurb .tags li:after,
#outer #main dl.meta dd ul.commas li:after,
#outer #main ul.tags.commas li:after {
  content: none !important;
}

#outer #main .blurb .tags li:not(:last-child):after,
#outer #main ul.tags.commas li:not(:last-child):after {
  content: " · " !important;
  color: #b9ad98 !important;
}

#outer #main .blurb .tags a,
#outer #main .blurb .tags a.tag,
#outer #main ul.tags.commas a.tag,
#outer #main .blurb .tags li.warnings strong {
  font: inherit !important;
  letter-spacing: 0 !important;
  text-transform: none !important;
  color: #b9ad98 !important;
}

#outer #main .blurb .tags li.relationships a,
#outer #main .blurb .tags li.relationships a.tag {
  font-weight: 700 !important;
  color: #efe4d0 !important;
}

#outer #main .blurb .tags li.characters a,
#outer #main .blurb .tags li.characters a.tag {
  color: #d8ccb6 !important;
}

#outer #main .blurb .tags li.warnings a,
#outer #main .blurb .tags li.warnings a.tag,
#outer #main .blurb .tags li.warnings strong {
  color: #ff4a33 !important;
  font-weight: 700 !important;
}

#outer #main .blurb .tags li.warnings a.tag[href*="Apply"],
#outer #main .blurb .tags li.warnings a[href*="Apply"] {
  color: #b9ad98 !important;
  font-weight: 400 !important;
}

#outer #main .blurb .tags a:hover,
#outer #main .blurb .tags a.tag:hover,
#outer #main .blurb .tags a.tag:focus,
#outer li:hover > a.tag {
  color: #ff4a33 !important;
  text-decoration: underline !important;
  background: transparent !important;
  outline: none !important;
}

#outer #main .blurb .summary,
#outer #main .blurb .summary p,
#outer #main .blurb blockquote.userstuff,
#outer #main .blurb blockquote.userstuff p,
#outer #main .blurb blockquote,
#outer #main li.blurb > blockquote.summary {
  background: transparent !important;
  border: none !important;
  font-style: normal !important;
  margin: 0 !important;
  padding: 0 !important;
  text-align: left !important;
}

#outer #main li.blurb > blockquote.summary,
#outer #main li.blurb > .summary {
  float: none !important;
  clear: both !important;
  box-sizing: border-box !important;
  width: auto !important;
  max-width: 31em !important;
  margin: 14px 0 0 !important;
}

#outer #main .blurb .summary,
#outer #main .blurb .summary p,
#outer #main .blurb blockquote.userstuff,
#outer #main .blurb blockquote.userstuff p {
  font-family: "Space Grotesk","Helvetica Neue",Helvetica,Arial,sans-serif !important;
  font-size: 15.5px !important;
  line-height: 1.5 !important;
  color: #efe4d0 !important;
}

#outer #main .blurb blockquote.summary p,
#outer #main .blurb .summary p,
#outer #main li.blurb .user.module blockquote.userstuff p,
#outer #main .bookmark .user blockquote.userstuff p {
  margin: 0 0 0.75em !important;
}

#outer #main .blurb blockquote.summary p:last-child,
#outer #main .blurb .summary p:last-child,
#outer #main li.blurb .user.module blockquote.userstuff p:last-child,
#outer #main .bookmark .user blockquote.userstuff p:last-child {
  margin-bottom: 0 !important;
}

#outer #main li.blurb > ul.series,
#outer #main .blurb ul.series {
  position: static !important;
  float: none !important;
  clear: both !important;
  background: transparent !important;
  border: none !important;
  margin: 8px 0 0 !important;
  padding: 0 !important;
  list-style: none !important;
  font-family: "JetBrains Mono","SF Mono",Menlo,Consolas,"Courier New",monospace !important;
  font-size: 11px !important;
  letter-spacing: 0.1em !important;
  text-transform: uppercase !important;
  color: #b9ad98 !important;
}

#outer #main li.blurb > ul.series li {
  display: inline !important;
  background: transparent !important;
  border: none !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main li.blurb > ul.series li + li:before {
  content: " · " !important;
  color: #b9ad98 !important;
}

#outer #main li.blurb > ul.series a {
  color: #b9ad98 !important;
}

#outer #main .blurb dl.stats,
#outer #main li.blurb > dl.stats {
  display: flex !important;
  flex-wrap: wrap !important;
  column-gap: 0 !important;
  float: none !important;
  clear: both !important;
  width: auto !important;
  max-width: 100% !important;
  background: transparent !important;
  border: none !important;
  margin: 14px 0 0 !important;
  padding: 0 !important;
  text-align: left !important;
  overflow-wrap: break-word !important;
  font-family: "JetBrains Mono","SF Mono",Menlo,Consolas,"Courier New",monospace !important;
  font-size: 11px !important;
  letter-spacing: 0.1em !important;
  text-transform: uppercase !important;
}

#outer #main .blurb dl.stats dt,
#outer #main .blurb dl.stats dd,
#outer #main .blurb dl.stats dt.kudos,
#outer #main .blurb dl.stats dd.kudos {
  display: inline-block !important;
  float: none !important;
  clear: none !important;
  background: transparent !important;
  border: none !important;
  padding: 0 !important;
  vertical-align: baseline !important;
  font-family: "JetBrains Mono","SF Mono",Menlo,Consolas,"Courier New",monospace !important;
  font-size: 11px !important;
  line-height: 1.6 !important;
  margin: 0 0 4px !important;
}

#outer #main .blurb dl.stats dt,
#outer #main .blurb dl.stats dt.kudos {
  color: #b9ad98 !important;
  font-weight: 400 !important;
  margin-right: 6px !important;
}

#outer #main .blurb dl.stats dd,
#outer #main .blurb dl.stats dd.kudos {
  color: #efe4d0 !important;
  font-weight: 700 !important;
  margin-right: 22px !important;
}

#outer #main .blurb dl.stats dd a,
#outer #main .blurb dl.stats dd a:link,
#outer #main .blurb dl.stats dd a:visited,
#outer #main .blurb dl.stats dd.kudos a,
#outer #main .blurb dl.stats dd span,
#outer #main .blurb dl.stats dd strong {
  color: #efe4d0 !important;
  font: inherit !important;
  letter-spacing: inherit !important;
  text-transform: inherit !important;
  vertical-align: baseline !important;
}

#outer #main .blurb dl.stats dd a:hover {
  color: #ff4a33 !important;
  text-decoration: underline !important;
}

#outer #main .blurb dl.stats dt:before,
#outer #main .blurb dl.stats dd:before,
#outer #main .blurb .kudos:before,
#outer #main .stats .kudos:before,
#outer #main dl.stats .kudos:before,
#outer #main dl.stats dt.kudos:before,
#outer #main dl.stats dd.kudos:before,
#outer #main dl.statistics .kudos:before,
#outer #main dl.statistics dt.kudos:before,
#outer #main dl.statistics dd.kudos:before {
  content: none !important;
  display: none !important;
}

#outer #main dl.stats .kudos,
#outer #main dl.stats dt.kudos,
#outer #main dl.stats dd.kudos,
#outer #main .blurb .kudos,
#outer #main .stats .kudos,
#outer #main.stats-index .kudos,
#outer #main dl.statistics .kudos {
  background: none !important;
  border: none !important;
  border-left: none !important;
  padding-left: 0 !important;
}

#outer #main li.blurb > ul.actions,
#outer #main li.blurb > p.actions,
#outer #main li.blurb .actions {
  float: none !important;
  clear: both !important;
  background: transparent !important;
  border: none !important;
  margin: 14px 0 0 !important;
  padding: 0 !important;
  text-align: left !important;
}

#outer #main li.blurb > div.new.dynamic,
#outer #main li.blurb > div.dynamic {
  clear: both !important;
  float: none !important;
}

#outer #main .bookmark div.user,
#outer #main .bookmark div.user.module,
#outer #main li.bookmark div.user,
#outer #main li.blurb > .user,
#outer #main li.blurb > .user.module {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  border-top: 1px solid rgba(229,184,92,.3) !important;
  margin: 16px 0 0 !important;
  padding: 12px 0 0 !important;
  float: none !important;
  clear: both !important;
  width: auto !important;
}

#outer #main .bookmark .user blockquote.userstuff,
#outer #main .bookmark .user .userstuff p,
#outer #main li.blurb .user.module blockquote.userstuff {
  background: transparent !important;
  border: none !important;
  padding: 0 !important;
  margin: 0.5em 0 0 !important;
  text-align: left !important;
  font-family: "Space Grotesk","Helvetica Neue",Helvetica,Arial,sans-serif !important;
  font-size: 15px !important;
  line-height: 1.5 !important;
  max-width: 31em !important;
  color: #efe4d0 !important;
}

#outer #main .bookmark .user .byline,
#outer #main .bookmark .user h5.byline,
#outer #main li.blurb .user.module h5.byline,
#outer #main li.blurb .user.module .byline.heading {
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
  color: #b9ad98 !important;
  font-family: "Space Grotesk","Helvetica Neue",Helvetica,Arial,sans-serif !important;
  font-weight: 400 !important;
  font-size: 13px !important;
  letter-spacing: 0 !important;
  text-transform: none !important;
}

#outer #main .bookmark .user .byline a,
#outer #main li.blurb .user.module h5.byline a {
  font-weight: 700 !important;
  color: #ff4a33 !important;
}

#outer #main .bookmark .user .datetime,
#outer #main .bookmark div.user .datetime,
#outer #main li.blurb .user.module .datetime,
#outer #main li.blurb .user.module p.datetime {
  position: static !important;
  float: none !important;
  top: auto !important;
  right: auto !important;
  display: block !important;
  width: auto !important;
  height: auto !important;
  margin: 4px 0 0 !important;
  padding: 0 !important;
  border: none !important;
  background: none !important;
  text-align: left !important;
  font-family: "JetBrains Mono","SF Mono",Menlo,Consolas,"Courier New",monospace !important;
  font-weight: 400 !important;
  font-size: 11px !important;
  letter-spacing: 0.12em !important;
  line-height: 1.4 !important;
  text-transform: uppercase !important;
  color: #b9ad98 !important;
}

#outer #main li.blurb .user.module ul.meta,
#outer #main li.blurb .user.module ul.meta.tags {
  display: block !important;
  background: transparent !important;
  border: none !important;
  margin: 0.4em 0 0 !important;
  padding: 0 !important;
  list-style: none !important;
  max-width: 100% !important;
  overflow-wrap: anywhere !important;
  font-size: 12.5px !important;
}

#outer #main li.blurb .user.module ul.meta li {
  display: inline !important;
  background: transparent !important;
  border: none !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main li.blurb .user.module ul.meta li:not(:last-child):after {
  content: ", " !important;
}

#outer #main li.blurb .user.module ul.meta:after,
#outer #main .bookmark .user ul.meta:after {
  content: none !important;
  display: none !important;
}

#outer #main li.blurb .user.module ul.meta a:hover {
  color: #ff4a33 !important;
  text-decoration: underline !important;
}

#outer #main li.blurb .user.module ul.actions,
#outer #main .bookmark .user ul.actions {
  margin-top: 14px !important;
}

#outer #main p.status,
#outer #main p.status a,
#outer #main p.status span,
#outer #main .bookmark p.status,
#outer #main .bookmark p.status a,
#outer #main .bookmark p.status span,
#outer #main li.blurb p.status {
  display: inline !important;
  position: static !important;
  float: none !important;
  background: none !important;
  background-image: none !important;
  border: none !important;
  outline: none !important;
  text-indent: 0 !important;
  width: auto !important;
  height: auto !important;
  overflow: visible !important;
  padding: 0 !important;
  margin: 0 !important;
}

#outer #main p.status a,
#outer #main p.status > span,
#outer #main .bookmark p.status a,
#outer #main .bookmark p.status > span {
  font-size: 0 !important;
  margin: 0 16px 0 0 !important;
}

#outer #main p.status .text,
#outer #main .bookmark p.status .text {
  position: static !important;
  display: inline !important;
  width: auto !important;
  height: auto !important;
  clip: auto !important;
  overflow: visible !important;
  font-family: "JetBrains Mono","SF Mono",Menlo,Consolas,"Courier New",monospace !important;
  font-weight: 700 !important;
  font-size: 11px !important;
  letter-spacing: 0.14em !important;
  text-transform: uppercase !important;
  color: #b9ad98 !important;
}

#outer #main p.status .rec .text,
#outer #main .bookmark p.status .rec .text {
  color: #ff4a33 !important;
}

#outer #main p.status span.count,
#outer #main .bookmark p.status span.count,
#outer #main li.bookmark.blurb > p.status span.count,
#outer #main li.blurb > p.status span.count {
  display: none !important;
}

#outer #main p.status span.count:before,
#outer #main .bookmark p.status span.count:before {
  content: none !important;
}

#outer #main .bookmark p.status,
#outer #main li.bookmark.blurb > p.status,
#outer #main li.blurb > p.status {
  display: block !important;
  margin: 0 0 10px !important;
}

#outer #main div.new.dynamic:not(:empty),
#outer #main li.blurb div.dynamic:not(:empty),
#outer #main #dynamic-bookmark:not(:empty) {
  box-sizing: border-box !important;
  max-width: 100% !important;
  background: #151313 !important;
  border: 1px solid rgba(229,184,92,.6) !important;
  box-shadow: none !important;
  margin: 0.6em 0 !important;
  padding: 1em 1.2em !important;
  color: #efe4d0 !important;
}

#outer #main li.user.short.blurb,
#outer #main.bookmarks-index li.user.short.blurb {
  display: block;
  overflow: visible !important;
  box-sizing: border-box !important;
  max-width: 100% !important;
  background: transparent !important;
  border: none !important;
  border-top: 1px solid rgba(229,184,92,.3) !important;
  box-shadow: none !important;
  margin: 0 !important;
  padding: 14px 0 !important;
  min-height: 0 !important;
}

#outer #main li.user.short.blurb:before,
#outer #main li.user.short.blurb:after {
  content: none !important;
  display: none !important;
}

#outer #main ol.index > li.user.short.blurb,
#outer #main ul.index > li.user.short.blurb,
#outer #main ol.bookmark.index > li.user.short.blurb {
  border-bottom: none !important;
}

#outer #main li.user.short.blurb .header.module {
  display: flex !important;
  flex-direction: column !important;
  position: relative !important;
  min-height: 0 !important;
  margin: 0 !important;
  padding: 0 !important;
  border: none !important;
  overflow: visible !important;
}

#outer #main li.user.short.blurb .header.module h5.byline,
#outer #main li.user.short.blurb .header.module .byline {
  order: 2 !important;
  margin: 0 !important;
  padding: 0 !important;
  font-family: "JetBrains Mono","SF Mono",Menlo,Consolas,"Courier New",monospace !important;
  font-weight: 700 !important;
  font-size: 0.85em !important;
  letter-spacing: 0.14em !important;
  text-transform: uppercase !important;
  color: #efe4d0 !important;
}

#outer #main li.user.short.blurb p.status,
#outer #main li.user.short.blurb .header.module p.status {
  order: 1 !important;
  margin: 0 0 0.4em !important;
}

#outer #main li.user.short.blurb .header.module .datetime,
#outer #main li.user.short.blurb .header .datetime,
#outer #main li.user.short.blurb p.datetime {
  position: static !important;
  float: none !important;
  order: 3 !important;
  align-self: flex-start !important;
  width: auto !important;
  height: auto !important;
  margin: 0.4em 0 0 !important;
  padding: 0 !important;
  border: none !important;
  background: none !important;
  text-align: left !important;
  white-space: normal !important;
  font-family: "JetBrains Mono","SF Mono",Menlo,Consolas,"Courier New",monospace !important;
  font-size: 11px !important;
  letter-spacing: 0.12em !important;
  text-transform: uppercase !important;
  color: #b9ad98 !important;
}

#outer #main li.user.short.blurb > blockquote.summary,
#outer #main li.user.short.blurb > .summary,
#outer #main li.user.short.blurb blockquote.userstuff,
#outer #main li.user.short.blurb blockquote.userstuff.summary,
#outer #main li.user.short.blurb .notes {
  float: none !important;
  clear: both !important;
  box-sizing: border-box !important;
  width: auto !important;
  max-width: 31em !important;
  margin: 10px 0 0 !important;
  padding: 0 !important;
  border: none !important;
}

#outer #main li.user.blurb,
#outer #main li.pseud.blurb,
#outer #main li.collection.blurb,
#outer #main li.skin.blurb,
#outer #main li.tag.blurb,
#outer #main li.comment.blurb,
#outer #main li.prompt.blurb,
#outer #main li.signup.blurb {
  display: block;
  background: transparent !important;
  border: none !important;
  border-top: 1px solid rgba(229,184,92,.3) !important;
  padding: 14px 0 !important;
  margin: 0 !important;
}

#outer #main li.user.blurb .header.module,
#outer #main li.pseud.blurb .header.module,
#outer #main li.collection.blurb .header,
#outer #main li.collection.blurb .header.module {
  display: block !important;
  position: relative !important;
  min-height: 52px !important;
  padding: 0 0 0 64px !important;
  margin: 0 !important;
  border: none !important;
}

#outer #main li.user.blurb .header .icon,
#outer #main li.pseud.blurb .header .icon,
#outer #main li.collection.blurb .header .icon {
  position: absolute !important;
  top: 0 !important;
  left: 0 !important;
  float: none !important;
  margin: 0 !important;
  padding: 0 !important;
  width: 48px !important;
  height: 48px !important;
  overflow: hidden !important;
  border: 1px solid rgba(229,184,92,.6) !important;
}

#outer #main li.user.blurb .header .icon img,
#outer #main li.pseud.blurb .header .icon img,
#outer #main li.collection.blurb .header .icon img {
  display: block !important;
  width: auto !important;
  height: auto !important;
  max-width: 48px !important;
  max-height: 48px !important;
  border: none !important;
}

#outer #main li.user.blurb .header .heading,
#outer #main li.pseud.blurb .header .heading,
#outer #main li.collection.blurb .header .heading {
  margin: 0 !important;
  padding: 0 !important;
  font-family: Unbounded,"Arial Black","Helvetica Neue",Arial,sans-serif !important;
  font-weight: 700 !important;
  font-size: 22px !important;
  letter-spacing: -.01em !important;
  text-transform: none !important;
}

#outer #main li.user.blurb .header .heading a,
#outer #main li.collection.blurb .header .heading a {
  font-size: 1em !important;
  color: #efe4d0 !important;
}

#outer #main li.skin.blurb .header,
#outer #main li.skin.blurb .header.module {
  display: block !important;
  position: relative !important;
  min-height: 0 !important;
  padding: 0 !important;
}

#outer #main li.skin.blurb .header .icon,
#outer #main li.skin.blurb .header p.icon,
#outer #main .skins li.blurb .header .icon,
#outer #main .skins li.blurb .header p.icon,
#outer #main .skins .icon,
#outer #main .skins p.icon {
  display: block !important;
  position: static !important;
  float: none !important;
  box-sizing: border-box !important;
  width: auto !important;
  height: auto !important;
  max-width: 100% !important;
  margin: 0 0 1em !important;
  padding: 0 !important;
  background: transparent !important;
  border: 1px solid rgba(229,184,92,.6) !important;
  overflow: visible !important;
}

#outer #main li.skin.blurb .header .icon img,
#outer #main li.skin.blurb .header p.icon img,
#outer #main .skins li.blurb .header .icon img,
#outer #main .skins .icon img,
#outer #main .skin .icon img {
  display: block !important;
  width: auto !important;
  height: auto !important;
  max-width: 100% !important;
  max-height: none !important;
  margin: 0 !important;
  border: none !important;
}

#outer #main li.blurb h6.meta.heading {
  display: block !important;
  background: transparent !important;
  border: none !important;
  margin: 14px 0 4px !important;
  padding: 0 !important;
  font-family: "JetBrains Mono","SF Mono",Menlo,Consolas,"Courier New",monospace !important;
  font-weight: 700 !important;
  font-size: 11px !important;
  letter-spacing: 0.14em !important;
  text-transform: uppercase !important;
  color: #b9ad98 !important;
}

#outer #main li.blurb.draft,
#outer #main li.draft {
  border-color: #ff4a33 !important;
}

#outer #main .prompt .blurb,
#outer #main .signup .blurb,
#outer #main dl.prompt {
  background: transparent !important;
}

#outer #main dl.prompt dt,
#outer #main dl.prompt dd {
  border: none !important;
}

#outer #main ul.series.index li,
#outer #main .series .index li {
  background: transparent !important;
}

#outer #main.works-show dl.meta,
#outer #main.chapters-show dl.meta,
#outer #main.works-show ul.chapter.actions,
#outer #main.chapters-show ul.chapter.actions,
#outer #main.works-show > ul.work.navigation.actions,
#outer #main.chapters-show > ul.work.navigation.actions,
#outer #main .work > ul.work.navigation.actions,
#outer #main #feedback,
#outer #main .feedback,
#outer #main #comments_placeholder,
#outer #main #add_comment_placeholder,
#outer #main #kudos,
#outer #main #add_comment {
  box-sizing: border-box !important;
  max-width: none !important;
  margin-left: 0 !important;
  margin-right: 0 !important;
}

#outer #main #feedback #comments_placeholder,
#outer #main #feedback #kudos,
#outer #main #feedback #add_comment_placeholder,
#outer #main .feedback #comments_placeholder {
  max-width: 100% !important;
}

#outer #main dl.meta,
#outer #main dl.work.meta,
#outer #main dl.series.meta,
#outer #main dl.bookmark.meta {
  display: flow-root !important;
  box-sizing: border-box !important;
  background: transparent !important;
  border: none !important;
  border-top: 3px solid rgba(229,184,92,.6) !important;
  box-shadow: none !important;
  max-width: 100% !important;
  margin: 0 0 44px !important;
  padding: 0 !important;
}

#outer #main dl.meta > dt,
#outer #main dl.meta > dd,
#outer #main dl.work.meta > dt,
#outer #main dl.work.meta > dd {
  box-sizing: border-box !important;
  max-width: none !important;
  min-width: 0 !important;
  background: transparent !important;
  border: none !important;
}

#outer #main dl.meta > dt,
#outer #main dl.work.meta > dt {
  float: left !important;
  clear: left !important;
  width: 180px !important;
  margin: 0 30px 0 0 !important;
  padding: 15px 0 0 !important;
  text-align: left !important;
  overflow-wrap: normal !important;
  font-family: "JetBrains Mono","SF Mono",Menlo,Consolas,"Courier New",monospace !important;
  font-weight: 700 !important;
  font-size: 11px !important;
  letter-spacing: 0.14em !important;
  line-height: 1.6 !important;
  text-transform: uppercase !important;
  color: #b9ad98 !important;
}

#outer #main dl.meta > dt a,
#outer #main dl.work.meta > dt a {
  color: inherit !important;
  border: none !important;
}

#outer #main dl.meta > dd,
#outer #main dl.work.meta > dd {
  display: flow-root !important;
  position: relative !important;
  float: none !important;
  clear: none !important;
  width: auto !important;
  min-width: 60% !important;
  margin: 0 !important;
  padding: 12px 0 12px !important;
  border-bottom: 1px solid rgba(229,184,92,.3) !important;
  overflow-wrap: break-word !important;
  font-family: "Space Grotesk","Helvetica Neue",Helvetica,Arial,sans-serif !important;
  font-size: 14px !important;
  line-height: 1.65 !important;
  color: #efe4d0 !important;
}

#outer #main dl.meta > dd:before,
#outer #main dl.work.meta > dd:before {
  content: none !important;
}

#outer #main dl.meta > dd:after,
#outer #main dl.work.meta > dd:after {
  content: "" !important;
  display: block !important;
  position: absolute !important;
  left: -210px !important;
  bottom: -1px !important;
  width: 180px !important;
  height: 1px !important;
  margin: 0 !important;
  padding: 0 !important;
  background: rgba(229,184,92,.3) !important;
  visibility: visible !important;
  clear: none !important;
}

#outer #main dl.meta dd ul,
#outer #main dl.meta dd ul.commas {
  display: inline !important;
  margin: 0 !important;
  padding: 0 !important;
  list-style: none !important;
}

#outer #main dl.meta dd ul li,
#outer #main dl.meta dd ul.commas li {
  display: inline !important;
  float: none !important;
  margin: 0 !important;
  padding: 0 !important;
  border: none !important;
}

#outer #main dl.meta dd ul.commas li:not(:last-child):after {
  content: ", " !important;
  color: #b9ad98 !important;
}

#outer #main dl.meta dd a,
#outer #main dl.meta dd a.tag {
  font-weight: 400 !important;
  border-bottom: none !important;
  color: #efe4d0 !important;
}

#outer #main dl.meta dd.relationship a.tag,
#outer #main dl.meta dd.fandom a.tag {
  font-weight: 700 !important;
}

#outer #main dl.meta dd a:hover,
#outer #main dl.meta dd a.tag:hover {
  color: #ff4a33 !important;
  text-decoration: underline !important;
  background: transparent !important;
}

#outer #main dl.meta dd.warning a,
#outer #main dl.meta dd.warning a.tag {
  color: #ff4a33 !important;
  font-weight: 700 !important;
}

#outer #main dl.meta dd.rating a[href*="Explicit"] {
  color: #ff4a33 !important;
  font-weight: 700 !important;
}

#outer #main dl.meta dd.series span.series .divider {
  display: inline-block !important;
  width: 22px !important;
}

#outer #main dl.meta dd.series span.series .divider:before,
#outer #main dl.meta dd.series span.series .divider:after {
  content: none !important;
}

#outer #main dl.meta dd.series span.series .position a {
  font-weight: 700 !important;
}

#outer #main dl.meta dd.series a.previous,
#outer #main dl.meta dd.series a.next {
  font-family: "JetBrains Mono","SF Mono",Menlo,Consolas,"Courier New",monospace !important;
  font-weight: 700 !important;
  font-size: 11px !important;
  letter-spacing: 0.14em !important;
  text-transform: uppercase !important;
  white-space: nowrap !important;
}

#outer #main dl.meta dd.stats,
#outer #main dl.work.meta dd.stats {
  padding-top: 14px !important;
  padding-bottom: 8px !important;
}

#outer #main dl.meta dl.stats,
#outer #main dl.work.meta dl.stats {
  display: block !important;
  column-width: 190px !important;
  column-gap: 30px !important;
  column-fill: balance !important;
  float: none !important;
  clear: none !important;
  width: auto !important;
  max-width: none !important;
  background: transparent !important;
  border: none !important;
  margin: 0 !important;
  padding: 0 !important;
  text-align: left !important;
  font-family: "JetBrains Mono","SF Mono",Menlo,Consolas,"Courier New",monospace !important;
  font-size: 11px !important;
  letter-spacing: 0.12em !important;
  line-height: 2 !important;
  text-transform: uppercase !important;
  white-space: nowrap !important;
}

#outer #main dl.meta dl.stats dt,
#outer #main dl.work.meta dl.stats dt {
  display: inline-block !important;
  float: none !important;
  box-sizing: border-box !important;
  min-width: 8.5em !important;
  margin: 0 !important;
  padding: 0 8px 0 0 !important;
  border: none !important;
  background: transparent !important;
  vertical-align: baseline !important;
  white-space: nowrap !important;
  line-height: 2 !important;
  color: #b9ad98 !important;
  font-weight: 400 !important;
}

#outer #main dl.meta dl.stats dd,
#outer #main dl.work.meta dl.stats dd {
  display: inline !important;
  float: none !important;
  min-width: 0 !important;
  margin: 0 !important;
  padding: 0 !important;
  border: none !important;
  background: transparent !important;
  white-space: nowrap !important;
  line-height: 2 !important;
  color: #efe4d0 !important;
  font-weight: 700 !important;
}

#outer #main dl.meta dl.stats dd:after,
#outer #main dl.work.meta dl.stats dd:after {
  content: "\A" !important;
  white-space: pre !important;
  display: inline !important;
}

#outer #main dl.meta dl.stats dd a,
#outer #main dl.meta dl.stats dd a:visited {
  color: #ff4a33 !important;
  font-weight: 700 !important;
  border: none !important;
}

#outer #main .profile .meta,
#outer #main .user.home dl.meta {
  max-width: none !important;
  border: 1px solid rgba(229,184,92,.3) !important;
}

#outer #main #workskin {
  position: relative !important;
  box-sizing: border-box !important;
  max-width: 100% !important;
  margin: 0 !important;
  padding: 0 !important;
  overflow: visible !important;
  background: transparent !important;
  border: none !important;
  box-shadow: none !important;
}

#outer #main #workskin:before,
#outer #main #workskin:after {
  content: none !important;
}

#outer #main #workskin .module,
#outer #main #workskin div.userstuff.module,
#outer #main #workskin .userstuff[role="article"],
#outer #main #workskin .chapter .module,
#outer #main #workskin .preface,
#outer #main #workskin .afterword {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  padding: 0 !important;
}

#outer #main div.preface,
#outer #main div.afterword,
#outer #main .chapter .preface,
#outer #main #workskin .preface,
#outer #main #workskin .afterword {
  background: transparent !important;
  border: none !important;
  margin: 0 !important;
  padding: 0 !important;
  float: none !important;
  width: auto !important;
}

#outer #main div.preface .notes,
#outer #main div.preface .summary,
#outer #main div.preface .series,
#outer #main div.preface .children,
#outer #main div.preface .module,
#outer #main #workskin .preface .module {
  min-height: 0 !important;
  float: none !important;
  width: auto !important;
}

#outer #main #workskin > .preface:first-child {
  margin: 0 0 12px !important;
}

#outer #main #workskin .afterword.preface {
  margin-bottom: 40px !important;
}

#outer #main #workskin > .preface > .title,
#outer #main #workskin h2.title.heading {
  background: none !important;
  border: none !important;
  margin: 0 !important;
  padding: 0 !important;
  overflow-wrap: break-word !important;
  font-family: Unbounded,"Arial Black","Helvetica Neue",Arial,sans-serif !important;
  font-weight: 700 !important;
  font-size: 40px !important;
  line-height: 1 !important;
  letter-spacing: -.01em !important;
  text-transform: none !important;
  color: #efe4d0 !important;
  max-width: 18em !important;
  text-align: left !important;
}

#outer #main #workskin > .preface > .byline,
#outer #main #workskin .preface h3.byline {
  background: none !important;
  border: none !important;
  padding: 0 !important;
  margin: 18px 0 0 !important;
  font-family: "Space Grotesk","Helvetica Neue",Helvetica,Arial,sans-serif !important;
  font-weight: 700 !important;
  font-size: 14px !important;
  letter-spacing: 0 !important;
  text-transform: none !important;
  color: #ff4a33 !important;
  text-align: left !important;
}

#outer #main #workskin > .preface > .byline:before {
  content: "by " !important;
  color: #b9ad98 !important;
  font-weight: 400 !important;
}

#outer #main #workskin > .preface > .byline a {
  color: #ff4a33 !important;
}

#outer #main #workskin > .preface > .byline a:hover {
  text-decoration: underline !important;
}

#outer #main #workskin .summary.module,
#outer #main #workskin .notes.module,
#outer #main #workskin .preface .module,
#outer #main #workskin .afterword .module,
#outer #main #workskin .children.module,
#outer #main #workskin .series.module {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: flex-start !important;
  justify-content: flex-start !important;
  column-gap: 0 !important;
  margin: 36px 0 0 !important;
  padding: 12px 0 0 !important;
  border-top: 1px solid rgba(229,184,92,.3) !important;
}

#outer #main #workskin .summary.module h3.heading,
#outer #main #workskin .notes.module h3.heading,
#outer #main #workskin .preface .module h3.heading,
#outer #main #workskin .afterword h3.heading,
#outer #main #workskin .children.module h3.heading,
#outer #main #workskin .series.module h3.heading {
  flex: 1 1 0px !important;
  order: 0 !important;
  box-sizing: border-box !important;
  min-width: 80px !important;
  max-width: none !important;
  width: auto !important;
  margin: 0 30px 8px 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
  font-family: "JetBrains Mono","SF Mono",Menlo,Consolas,"Courier New",monospace !important;
  font-weight: 700 !important;
  font-size: 11px !important;
  letter-spacing: 0.14em !important;
  text-transform: uppercase !important;
  color: #b9ad98 !important;
}

#outer #main #workskin .summary.module:after,
#outer #main #workskin .notes.module:after,
#outer #main #workskin .preface .module:after,
#outer #main #workskin .afterword .module:after,
#outer #main #workskin .children.module:after,
#outer #main #workskin .series.module:after {
  content: "" !important;
  display: block !important;
  flex: 1 1 0px !important;
  order: 1 !important;
  min-width: 80px !important;
  height: 0 !important;
  margin: 0 0 0 30px !important;
  padding: 0 !important;
  visibility: hidden !important;
}

#outer #main #workskin .summary.module > blockquote,
#outer #main #workskin .notes.module > blockquote,
#outer #main #workskin .preface .module > blockquote,
#outer #main #workskin .afterword .module > blockquote,
#outer #main #workskin .preface .module > ul,
#outer #main #workskin .afterword .module > ul,
#outer #main #workskin .children.module > ul,
#outer #main #workskin .series.module > ul,
#outer #main #workskin .preface .module > p,
#outer #main #workskin .afterword .module > p,
#outer #main #workskin .notes.module > p {
  flex: 0 1 640px !important;
  order: 0 !important;
  box-sizing: border-box !important;
  min-width: 0 !important;
  width: auto !important;
  max-width: 640px !important;
  margin: 0 auto !important;
  font-size: 14px !important;
  line-height: 1.55 !important;
}

#outer #main #workskin .summary.module > h3 ~ * ~ *,
#outer #main #workskin .notes.module > h3 ~ * ~ *,
#outer #main #workskin .preface .module > h3 ~ * ~ *,
#outer #main #workskin .afterword .module > h3 ~ * ~ *,
#outer #main #workskin .children.module > h3 ~ * ~ *,
#outer #main #workskin .series.module > h3 ~ * ~ * {
  order: 2 !important;
  margin: 10px auto 0 !important;
}

#outer #main #workskin .summary.module blockquote,
#outer #main #workskin .notes.module blockquote,
#outer #main #workskin .preface .summary blockquote,
#outer #main #workskin .module blockquote.userstuff {
  background: transparent !important;
  border: none !important;
  padding: 0 !important;
  font-family: "Space Grotesk","Helvetica Neue",Helvetica,Arial,sans-serif !important;
  font-style: normal !important;
  font-size: 16.5px !important;
  line-height: 1.5 !important;
  color: #efe4d0 !important;
}

#outer #main #workskin .summary.module blockquote > p,
#outer #main #workskin .notes.module blockquote > p,
#outer #main #workskin .preface .module blockquote > p,
#outer #main #workskin .afterword .module blockquote > p,
#outer #main #workskin .summary.module blockquote > ul,
#outer #main #workskin .notes.module blockquote > ul,
#outer #main #workskin .summary.module blockquote > ol,
#outer #main #workskin .notes.module blockquote > ol {
  max-width: 100% !important;
  margin: 0 0 0.75em !important;
}

#outer #main #workskin .summary.module blockquote p:last-child,
#outer #main #workskin .notes.module blockquote p:last-child,
#outer #main #workskin .preface .module blockquote p:last-child,
#outer #main #workskin .afterword .module blockquote p:last-child {
  margin-bottom: 0 !important;
}

#outer #main #workskin .notes.module > blockquote + p {
  margin-top: 10px !important;
}

#outer #main .chapter .title,
#outer #main #workskin .chapter .title,
#outer #main #workskin .chapter h3.title {
  display: block !important;
  box-sizing: border-box !important;
  max-width: 640px !important;
  margin: 54px auto 30px !important;
  padding: 14px 0 0 !important;
  background: none !important;
  border: none !important;
  border-top: 3px solid rgba(229,184,92,.6) !important;
  font-family: Unbounded,"Arial Black","Helvetica Neue",Arial,sans-serif !important;
  font-weight: 700 !important;
  font-size: 28px !important;
  line-height: 1.1 !important;
  letter-spacing: -.01em !important;
  text-transform: none !important;
  color: #efe4d0 !important;
  text-align: left !important;
  overflow-wrap: anywhere !important;
}

#outer #main .chapter .title:after {
  content: none !important;
}

#outer #main .chapter .title a,
#outer #main #workskin .chapter .title a {
  color: #ff4a33 !important;
  border: none !important;
}

#outer #main #workskin .userstuff.module,
#outer #main #workskin div.userstuff[role="article"],
#outer #main #workskin .chapter .userstuff {
  box-sizing: border-box !important;
  max-width: 640px !important;
  margin-left: auto !important;
  margin-right: auto !important;
}

#outer #main #workskin .userstuff,
#outer #main #workskin .userstuff p,
#outer #main #workskin .userstuff li,
#outer #main #workskin .userstuff dd,
#outer #main .chapter .userstuff p {
  background: transparent !important;
  font-family: "Space Grotesk","Helvetica Neue",Helvetica,Arial,sans-serif !important;
  font-size: 18px !important;
  line-height: 1.7 !important;
  color: #efe4d0 !important;
}

#outer #main .userstuff,
#outer #main .userstuff p,
#outer #main .userstuff li,
#outer #main .userstuff dd {
  color: #efe4d0 !important;
  background: transparent !important;
}

#outer #main #workskin div.userstuff[role="article"] > p:first-of-type:first-letter,
#outer #main #workskin div.userstuff.module > p:first-of-type:first-letter,
#outer #main #workskin div.userstuff blockquote p:first-of-type:first-letter,
#outer #main #workskin div.userstuff li p:first-of-type:first-letter,
#outer #main #workskin div.userstuff td p:first-of-type:first-letter {
  float: none !important;
  font-size: inherit !important;
  line-height: inherit !important;
  margin: 0 !important;
  padding: 0 !important;
  color: inherit !important;
  background: none !important;
  border: none !important;
  box-shadow: none !important;
}

#outer #main .userstuff a,
#outer #main #workskin .userstuff a,
#outer #main #workskin .userstuff a:visited {
  color: #efe4d0 !important;
  text-decoration: none !important;
  border-bottom: 1px solid #ff4a33 !important;
}

#outer #main .userstuff a:hover,
#outer #main #workskin .userstuff a:hover {
  color: #ff4a33 !important;
  border-bottom-color: #ff4a33 !important;
  text-decoration: none !important;
  background: transparent !important;
}

#outer #main .userstuff blockquote,
#outer #main #workskin .userstuff blockquote {
  background: transparent !important;
  border: none !important;
  border-left: 3px solid #ff4a33 !important;
  color: #efe4d0 !important;
  font-style: normal !important;
  margin: 1.2em 0 1.2em 0.6em !important;
  padding: 0 0 0 1.2em !important;
}

#outer #main #workskin .userstuff hr,
#outer #main .userstuff hr {
  border: 0 !important;
  border-top: 3px solid #ff4a33 !important;
  width: 48px !important;
  height: 0 !important;
  margin: 2.4em 0 !important;
  background: none !important;
}

#outer #main .userstuff pre,
#outer #main .userstuff code,
#outer #main .userstuff kbd,
#outer #main .userstuff samp,
#outer #main .userstuff tt,
#outer #main #workskin .userstuff pre,
#outer #main #workskin .userstuff code,
#outer #main #workskin .userstuff kbd,
#outer #main #workskin .userstuff samp {
  background: #1c1919 !important;
  color: #efe4d0 !important;
  border: 1px solid rgba(229,184,92,.3) !important;
  padding: 0.15em 0.4em !important;
  font-family: "JetBrains Mono","SF Mono",Menlo,Consolas,"Courier New",monospace !important;
  font-size: 0.9em !important;
}

#outer #main .userstuff pre,
#outer #main #workskin .userstuff pre {
  padding: 1em 1.2em !important;
  overflow-x: auto !important;
  white-space: pre-wrap !important;
  overflow-wrap: break-word !important;
  max-width: 100% !important;
  box-sizing: border-box !important;
}

#outer #main .userstuff table,
#outer #main .userstuff td,
#outer #main .userstuff th,
#outer #main #workskin .userstuff table,
#outer #main #workskin .userstuff td,
#outer #main #workskin .userstuff th {
  background: transparent !important;
  color: #efe4d0 !important;
  border-color: rgba(229,184,92,.3) !important;
}

#outer #main #workskin .userstuff img,
#outer #main #workskin .userstuff table {
  max-width: 100% !important;
  height: auto !important;
  box-sizing: border-box !important;
}

#outer #main .userstuff h1,
#outer #main .userstuff h2,
#outer #main .userstuff h3,
#outer #main .userstuff h4,
#outer #main .userstuff h5,
#outer #main .userstuff h6,
#outer #main #workskin .userstuff h1,
#outer #main #workskin .userstuff h2,
#outer #main #workskin .userstuff h3,
#outer #main #workskin .userstuff h4,
#outer #main #workskin .userstuff h5,
#outer #main #workskin .userstuff h6 {
  font-family: Unbounded,"Arial Black","Helvetica Neue",Arial,sans-serif !important;
  font-weight: 700 !important;
  text-transform: none !important;
  letter-spacing: -.01em !important;
  color: #efe4d0 !important;
  background: transparent !important;
  border: none !important;
  border-bottom: 1px solid rgba(229,184,92,.3) !important;
  padding-bottom: 0.3em !important;
}

#outer #main #workskin,
#outer #main #workskin .preface,
#outer #main #workskin .chapter,
#outer #main #workskin .userstuff {
  max-width: 100% !important;
  box-sizing: border-box !important;
}

#outer #main ul.chapter.actions,
#outer #main .chapter .actions {
  float: none !important;
  clear: both !important;
  display: flex !important;
  flex-wrap: wrap !important;
  column-gap: 6px !important;
  justify-content: flex-start !important;
  box-sizing: border-box !important;
  width: auto !important;
  max-width: 640px !important;
  background: transparent !important;
  margin: 0 auto 8px !important;
  padding: 0 0 1em !important;
  border: none !important;
}

#outer #main ul.chapter.actions li {
  float: none !important;
  display: inline-block !important;
  margin: 0 22px 6px 0 !important;
}

#outer #main .work > ul.work.navigation.actions,
#outer #main.works-show > ul.work.navigation.actions {
  margin-bottom: 26px !important;
  padding-bottom: 12px !important;
  border-bottom: 1px solid rgba(229,184,92,.3) !important;
}

#outer #main .work.navigation li,
#outer #main ul.work.navigation.actions > li,
#outer #main .work.navigation li.download,
#outer #main .work.navigation .download {
  position: relative !important;
  display: inline-block !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  box-shadow: none !important;
  margin-top: 0 !important;
  margin-bottom: 0 !important;
  padding: 0 !important;
}

#outer #main .work.navigation .download h4.heading,
#outer #main .work.navigation li.download h4 {
  display: block !important;
  margin: 0 0 0.4em !important;
  padding: 0 !important;
  font-weight: 700 !important;
  font-size: 11px !important;
  line-height: 1.3 !important;
  font-family: "JetBrains Mono","SF Mono",Menlo,Consolas,"Courier New",monospace !important;
  letter-spacing: 0.14em !important;
  text-transform: uppercase !important;
  color: #b9ad98 !important;
}

#outer #main .work.navigation .secondary,
#outer #main .work.navigation ul.expandable.secondary,
#outer #main .work.navigation .expanded + .secondary {
  position: absolute !important;
  top: 100% !important;
  right: auto !important;
  left: 0 !important;
  display: block !important;
  flex-wrap: nowrap !important;
  margin-top: 4px !important;
}

#outer #main .work.navigation li.download .secondary,
#outer #main .work.navigation li.download ul.expandable.secondary {
  left: auto !important;
  right: 0 !important;
}

#outer #main ul.actions,
#outer #main p.actions,
#outer #main ol.actions,
#outer #main li.actions,
#outer #main dd.actions,
#outer #main .navigation.actions,
#outer #main fieldset.actions,
#outer #main .submit.actions,
#outer #main p.submit {
  float: none !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  text-align: left !important;
  list-style: none !important;
}

#outer #main ul.actions,
#outer #main ol.actions,
#outer #main ul.navigation.actions,
#outer #main p.actions {
  display: flex !important;
  flex-wrap: wrap !important;
  column-gap: 6px !important;
  align-items: center !important;
}

#outer #main ul.expandable.secondary,
#outer #main ul.actions .expandable,
#outer #main ul.menu,
#outer #main #chapter_index {
  display: block !important;
}

#outer #main ul.navigation.actions > li:not(.narrow-shown),
#outer #main ul.actions > li:not(.narrow-shown),
#outer #main ol.actions > li:not(.narrow-shown) {
  display: inline-block !important;
  float: none !important;
  background: transparent !important;
  border: none !important;
  padding: 0 !important;
  vertical-align: middle !important;
}

#outer #main ul.navigation.actions > li.narrow-shown,
#outer #main ul.actions > li.narrow-shown {
  vertical-align: middle !important;
}

#outer #main ul.navigation.actions > li,
#outer #main ul.actions > li,
#outer #main ol.actions > li,
#outer #main .pagination li,
#outer #main ol.pagination > li,
#outer #main ul.chapter.actions li,
#outer #main li.comment ul.actions li,
#outer #main .inbox ul.actions li,
#outer #main fieldset.actions ul li,
#outer #main form.inbox fieldset.actions ul li,
#outer #main .feedback .actions li {
  margin: 0 18px 6px 0 !important;
}

#outer #main p.actions > a,
#outer #main p.actions > input,
#outer #main p.actions > form {
  margin: 0 18px 6px 0 !important;
}

#outer #main > ul.navigation.actions,
#outer #main > .navigation.actions.module > ul.navigation.actions {
  margin: 0 0 30px !important;
  padding-bottom: 12px !important;
  border-bottom: 1px solid rgba(229,184,92,.3) !important;
}

#outer #main > .navigation.actions.module {
  float: none !important;
  width: auto !important;
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
}

#outer #main > ul.navigation.actions + ol.pagination,
#outer #main > .navigation.actions.module + ol.pagination {
  border-top: none !important;
  margin-top: -8px !important;
  padding-top: 0 !important;
}

#outer #main .actions li form,
#outer #main ul.actions li form,
#outer #main li.comment ul.actions form,
#outer #main .inbox .actions form {
  display: inline-block !important;
  background: transparent !important;
  border: none !important;
  margin: 0 !important;
  padding: 0 !important;
  max-width: none !important;
}

#outer #main .actions a,
#outer #main .actions a:link,
#outer #main .actions a:visited,
#outer #main .actions input:not([type="checkbox"]):not([type="radio"]):not([type="text"]):not([type="search"]):not([type="email"]):not([type="password"]),
#outer #main .actions button,
#outer #main .action,
#outer #main .action:link,
#outer #main .action:visited,
#outer #main button,
#outer #main button[type="submit"],
#outer #main input[type="submit"],
#outer #main input[type="button"],
#outer #main input[type="reset"],
#outer #main .navigation a,
#outer #main .navigation button,
#outer #main .pagination a,
#outer #main .expandable > .action,
#outer #main p.submit input,
#outer #main .submit.actions input,
#outer #main .button,
#outer #main .narrow-shown a,
#outer #main p.narrow-shown a,
#outer #main a#go_to_filters,
#outer #main a#go_to_sort_and_filter {
  appearance: none !important;
  -webkit-appearance: none !important;
  display: inline-block !important;
  box-sizing: border-box !important;
  height: auto !important;
  min-height: 0 !important;
  max-height: none !important;
  overflow: visible !important;
  background-image: none !important;
  border-radius: 0 !important;
  text-decoration: none !important;
  cursor: pointer !important;
  vertical-align: middle !important;
  white-space: normal !important;
  background: transparent !important;
  border: 0 !important;
  border-bottom: 2px solid transparent !important;
  box-shadow: none !important;
  color: #efe4d0 !important;
  font-weight: 700 !important;
  font-size: 11px !important;
  line-height: 1.3 !important;
  font-family: "JetBrains Mono","SF Mono",Menlo,Consolas,"Courier New",monospace !important;
  letter-spacing: .16em !important;
  text-transform: uppercase !important;
  padding: 4px 0 !important;
  transform: none !important;
}

#outer #main .actions a:hover,
#outer #main .actions a:focus,
#outer #main .actions input:not([type="checkbox"]):not([type="radio"]):not([type="text"]):hover,
#outer #main .actions button:hover,
#outer #main .actions button:focus,
#outer #main .action:hover,
#outer #main .action:focus,
#outer #main button:hover,
#outer #main button:focus,
#outer #main input[type="submit"]:hover,
#outer #main input[type="submit"]:focus,
#outer #main input[type="button"]:hover,
#outer #main input[type="reset"]:hover,
#outer #main .navigation a:hover,
#outer #main .navigation a:focus,
#outer #main .navigation button:hover,
#outer #main .pagination a:hover,
#outer #main .pagination a:focus,
#outer #main .narrow-shown a:hover,
#outer #main a#go_to_filters:hover {
  text-decoration: none !important;
  background: transparent !important;
  border-bottom-color: #ff4a33 !important;
  color: #ff4a33 !important;
}

#outer #main .actions a:active,
#outer #main .actions button:active,
#outer #main .action:active,
#outer #main button:active,
#outer #main input[type="submit"]:active,
#outer #main .pagination a:active {
  color: #ff4a33 !important;
}

#outer #main input[type="submit"],
#outer #main button[type="submit"],
#outer #main p.submit input,
#outer #main .submit.actions input,
#outer #main input[type="button"],
#outer #main input[type="reset"],
#outer #main .actions input:not([type="checkbox"]):not([type="radio"]):not([type="text"]):not([type="search"]):not([type="email"]):not([type="password"]),
#outer #main #kudo_submit,
#outer #main input#kudo_submit,
#outer #main .kudos_button {
  background: #e2331f !important;
  border: 1px solid #e2331f !important;
  color: #e5b85c !important;
  padding: 9px 16px !important;
  line-height: 1.3 !important;
  box-shadow: none !important;
}

#outer #main input[type="submit"]:hover,
#outer #main button[type="submit"]:hover,
#outer #main input[type="button"]:hover,
#outer #main input[type="reset"]:hover,
#outer #main .actions input:not([type="checkbox"]):not([type="radio"]):not([type="text"]):hover,
#outer #main #kudo_submit:hover,
#outer #main input#kudo_submit:hover,
#outer #main .kudos_button:hover {
  background: #ff4a33 !important;
  border-color: #ff4a33 !important;
  color: #0c0b0b !important;
}

#outer #main .work.navigation input[type="submit"],
#outer #main ul.work.navigation.actions input[type="submit"],
#outer #main .work.navigation.actions input:not([type="checkbox"]):not([type="radio"]):not([type="text"]):not([type="search"]):not([type="email"]):not([type="password"]),
#outer #main .work.navigation button[type="submit"],
#outer #main ul.work.navigation.actions button[type="submit"],
#outer #main ul.chapter.actions button[type="submit"],
#outer #main ul.actions:not(.submit) button[type="submit"],
#outer #main ol.actions:not(.submit) button[type="submit"],
#outer #main .navigation button[type="submit"] {
  background: transparent !important;
  color: #efe4d0 !important;
  padding: 4px 0 !important;
  border: 0 !important;
  border-bottom: 2px solid transparent !important;
  box-shadow: none !important;
}

#outer #main .work.navigation input[type="submit"]:hover,
#outer #main ul.work.navigation.actions input[type="submit"]:hover,
#outer #main .work.navigation.actions input:not([type="checkbox"]):not([type="radio"]):not([type="text"]):not([type="search"]):not([type="email"]):not([type="password"]):hover,
#outer #main .work.navigation button[type="submit"]:hover,
#outer #main ul.work.navigation.actions button[type="submit"]:hover,
#outer #main ul.chapter.actions button[type="submit"]:hover,
#outer #main ul.actions:not(.submit) button[type="submit"]:hover,
#outer #main ol.actions:not(.submit) button[type="submit"]:hover,
#outer #main .navigation button[type="submit"]:hover,
#outer #main .work.navigation button[type="submit"]:focus,
#outer #main ul.work.navigation.actions button[type="submit"]:focus,
#outer #main ul.chapter.actions button[type="submit"]:focus,
#outer #main ul.actions:not(.submit) button[type="submit"]:focus,
#outer #main ol.actions:not(.submit) button[type="submit"]:focus,
#outer #main .navigation button[type="submit"]:focus {
  background: transparent !important;
  color: #ff4a33 !important;
  border-bottom-color: #ff4a33 !important;
}

#outer #main .actions .selected,
#outer #main .actions li.selected a,
#outer #main .actions .selected a,
#outer #main .actions button.selected,
#outer #main .actions input.selected,
#outer #main .actions .current,
#outer #main .actions span.current,
#outer #main .navigation .current,
#outer #main .navigation span.current,
#outer #main .navigation li.current a,
#outer #main .navigation .current a,
#outer #main .pagination .current,
#outer #main ol.pagination .current,
#outer #main ul.pagination .current,
#outer #main ul.navigation.actions > li.current,
#outer #main ul.navigation > li.current,
#outer #main ul.actions > li.current,
#outer #main ol.actions > li.current,
#outer #main ul.pagination > li.current,
#outer #main ol.pagination > li.current {
  display: inline-block !important;
  box-sizing: border-box !important;
  height: auto !important;
  min-height: 0 !important;
  max-height: none !important;
  overflow: visible !important;
  white-space: normal !important;
  background-image: none !important;
  border-radius: 0 !important;
  vertical-align: middle !important;
  background: transparent !important;
  border: 0 !important;
  border-bottom: 2px solid #ff4a33 !important;
  box-shadow: none !important;
  color: #ff4a33 !important;
  font-weight: 700 !important;
  font-size: 11px !important;
  line-height: 1.3 !important;
  font-family: "JetBrains Mono","SF Mono",Menlo,Consolas,"Courier New",monospace !important;
  letter-spacing: .16em !important;
  text-transform: uppercase !important;
  padding: 4px 0 !important;
  transform: none !important;
}

#outer #main .actions .selected a,
#outer #main .actions li.selected a,
#outer #main .navigation .current a,
#outer #main .pagination .current a,
#outer #main ul.navigation.actions > li.current > a,
#outer #main ul.navigation > li.current > a,
#outer #main ul.actions > li.current > a,
#outer #main ol.actions > li.current > a,
#outer #main ul.pagination > li.current > a,
#outer #main ol.pagination > li.current > a {
  display: block !important;
  box-sizing: border-box !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  box-shadow: none !important;
  color: inherit !important;
  font: inherit !important;
  letter-spacing: inherit !important;
  text-transform: inherit !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main button:disabled,
#outer #main input:disabled,
#outer #main select:disabled,
#outer #main textarea:disabled,
#outer #main .actions input:disabled,
#outer #main button:disabled:hover,
#outer #main input:disabled:hover,
#outer #main .actions input:disabled:hover,
#outer #main .actions .disabled,
#outer #main .actions .disabled:hover,
#outer #main .pagination .disabled,
#outer #main .pagination span.disabled {
  display: inline-block !important;
  cursor: default !important;
  opacity: 1 !important;
  background: transparent !important;
  border: 0 !important;
  border-bottom: 2px solid transparent !important;
  box-shadow: none !important;
  color: #b9ad98 !important;
  font-weight: 700 !important;
  font-size: 11px !important;
  line-height: 1.3 !important;
  font-family: "JetBrains Mono","SF Mono",Menlo,Consolas,"Courier New",monospace !important;
  letter-spacing: .16em !important;
  text-transform: uppercase !important;
  padding: 4px 0 !important;
  transform: none !important;
}

#outer #main .pagination,
#outer #main ol.pagination,
#outer #main ul.pagination,
#outer #main ol.pagination.actions,
#outer #main ol.pagination.actions.pagy {
  clear: both !important;
  float: none !important;
  width: auto !important;
  display: flex !important;
  flex-wrap: wrap !important;
  column-gap: 6px !important;
  justify-content: flex-start !important;
  align-items: center !important;
  background: transparent !important;
  border: none !important;
  border-top: 1px solid rgba(229,184,92,.3) !important;
  margin-top: 10px !important;
  padding-top: 18px !important;
  list-style: none !important;
}

#outer #main .pagination li,
#outer #main ol.pagination > li {
  display: inline-block !important;
  float: none !important;
  background: transparent !important;
  border: none !important;
  margin: 0 6px 6px 0 !important;
  padding: 0 !important;
}

#outer #main .pagination a,
#outer #main .pagination li a,
#outer #main .pagination li a:link,
#outer #main .pagination li a:visited,
#outer #main .pagination .current,
#outer #main .pagination li .current,
#outer #main ol.pagination .current,
#outer #main ul.pagination .current,
#outer #main ul.pagination > li.current,
#outer #main ol.pagination > li.current,
#outer #main .pagination .disabled,
#outer #main .pagination li .disabled,
#outer #main .pagination span.disabled {
  display: inline-flex !important;
  align-items: center !important;
  justify-content: center !important;
  box-sizing: border-box !important;
  min-width: 32px !important;
  height: 32px !important;
  margin: 0 !important;
  padding: 0 6px !important;
  border: 1px solid rgba(229,184,92,.6) !important;
  font-family: "JetBrains Mono","SF Mono",Menlo,Consolas,"Courier New",monospace !important;
  font-weight: 500 !important;
  font-size: 13px !important;
  letter-spacing: 0.04em !important;
  line-height: 1 !important;
  text-transform: none !important;
  color: #efe4d0 !important;
  background: transparent !important;
}

#outer #main .pagination a:hover,
#outer #main .pagination li a:hover {
  border-color: #ff4a33 !important;
  color: #ff4a33 !important;
}

#outer #main .pagination .current,
#outer #main .pagination li .current,
#outer #main ol.pagination .current,
#outer #main ul.pagination .current,
#outer #main ul.pagination > li.current,
#outer #main ol.pagination > li.current {
  background: #ff4a33 !important;
  border-color: #ff4a33 !important;
  color: #0c0b0b !important;
}

#outer #main .pagination .disabled,
#outer #main .pagination li .disabled,
#outer #main .pagination span.disabled {
  border-color: rgba(229,184,92,.3) !important;
  color: #b9ad98 !important;
}

#outer #main .pagination .previous a,
#outer #main .pagination li.previous a:link,
#outer #main .pagination li.previous a:visited,
#outer #main .pagination .next a,
#outer #main .pagination li.next a:link,
#outer #main .pagination li.next a:visited,
#outer #main .pagination .previous .disabled,
#outer #main .pagination li.previous .disabled,
#outer #main .pagination .next .disabled,
#outer #main .pagination li.next .disabled,
#outer #main .pagination .previous span,
#outer #main .pagination .next span {
  border: none !important;
  background: transparent !important;
  min-width: 0 !important;
  padding: 0 !important;
  font-family: "JetBrains Mono","SF Mono",Menlo,Consolas,"Courier New",monospace !important;
  font-weight: 700 !important;
  font-size: 11px !important;
  letter-spacing: 0.16em !important;
  text-transform: uppercase !important;
  color: #b9ad98 !important;
}

#outer #main .pagination .previous a:hover,
#outer #main .pagination .next a:hover {
  color: #ff4a33 !important;
}

#outer #main .pagination li.previous {
  margin-right: 14px !important;
}

#outer #main .pagination li.next {
  margin-left: 8px !important;
}

#outer #main .pagination .gap {
  background: transparent !important;
  border: none !important;
  box-shadow: none !important;
  color: #b9ad98 !important;
  font-family: "JetBrains Mono","SF Mono",Menlo,Consolas,"Courier New",monospace !important;
  padding: 0 0.3em !important;
  min-width: 0 !important;
}

#outer #main .feedback .actions,
#outer #main #feedback > ul.actions {
  justify-content: flex-start !important;
}

#outer #main .feedback .actions li {
  float: none !important;
  display: inline-block !important;
}

#outer #main .navigation.actions .expandable,
#outer #main .navigation.actions .secondary,
#outer #main ul.actions .expandable,
#outer #main ul.actions .secondary,
#outer #main .actions ul.expandable,
#outer #main .actions div.expandable,
#outer #main ul.expandable.secondary,
#outer #main li.download ul,
#outer #main li.chapter ul,
#outer #main li.share .expandable,
#outer #main .dropdown ul.menu,
#outer #main ul.menu,
#outer #main .download ul,
#outer #main #chapter_index {
  box-sizing: border-box !important;
  width: auto !important;
  min-width: 14em !important;
  max-width: 30em !important;
  height: auto !important;
  background: #151313 !important;
  background-image: none !important;
  border: 1px solid rgba(229,184,92,.6) !important;
  box-shadow: 0 8px 24px rgba(0,0,0,.6) !important;
  border-radius: 0 !important;
  margin: 0 !important;
  padding: 0 !important;
  text-align: left !important;
  overflow: visible !important;
  list-style: none !important;
  z-index: 40 !important;
}

#outer #main ul#chapter_index,
#outer ul#chapter_index,
#outer #main li.chapter ul.expandable.secondary,
#outer #main .navigation.actions li.chapter .expandable {
  width: 20em !important;
  min-width: 0 !important;
  max-width: 20em !important;
}

#outer #main ul.expandable.secondary > li,
#outer #main #chapter_index > li,
#outer #main li.download ul > li,
#outer #main li.chapter ul > li,
#outer #main .dropdown ul.menu > li,
#outer #main ul.menu > li,
#outer #main .navigation.actions .expandable li,
#outer #main .navigation.actions .secondary li,
#outer #main ul.actions .expandable li,
#outer #main ul.actions .secondary li {
  display: block !important;
  float: none !important;
  clear: both !important;
  box-sizing: border-box !important;
  width: 100% !important;
  min-width: 0 !important;
  max-width: 100% !important;
  background: transparent !important;
  border: none !important;
  border-bottom: 1px solid rgba(229,184,92,.3) !important;
  margin: 0 !important;
  padding: 0 !important;
  text-align: left !important;
  vertical-align: baseline !important;
}

#outer #main ul.expandable.secondary > li:last-child,
#outer #main #chapter_index > li:last-child,
#outer #main li.download ul > li:last-child,
#outer #main li.chapter ul > li:last-child,
#outer #main .dropdown ul.menu > li:last-child,
#outer #main ul.menu > li:last-child,
#outer #main .navigation.actions .expandable li:last-child,
#outer #main ul.actions .expandable li:last-child {
  border-bottom: none !important;
}

#outer #main ul.expandable.secondary li a,
#outer #main ul.expandable.secondary li .action,
#outer #main #chapter_index li a,
#outer #main #chapter_index a,
#outer #main li.download ul li a,
#outer #main li.chapter ul li a,
#outer #main .dropdown ul.menu li a,
#outer #main ul.menu li a,
#outer #main .navigation.actions .expandable a,
#outer #main .navigation.actions .secondary a,
#outer #main ul.actions .expandable a,
#outer #main ul.actions .secondary a,
#outer #main .actions .expandable a,
#outer #main li.chapter form ~ a,
#outer #main #chapter_index form ~ a {
  display: block !important;
  box-sizing: border-box !important;
  float: none !important;
  clear: both !important;
  width: 100% !important;
  max-width: 100% !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  box-shadow: none !important;
  border-radius: 0 !important;
  color: #efe4d0 !important;
  font-weight: 700 !important;
  font-size: 11px !important;
  line-height: 1.5 !important;
  font-family: "JetBrains Mono","SF Mono",Menlo,Consolas,"Courier New",monospace !important;
  letter-spacing: .14em !important;
  text-transform: uppercase !important;
  text-align: left !important;
  text-decoration: none !important;
  margin: 0 !important;
  padding: 0.6em 1.1em !important;
  transform: none !important;
}

#outer #main ul.expandable.secondary li a:hover,
#outer #main ul.expandable.secondary li a:focus,
#outer #main #chapter_index li a:hover,
#outer #main #chapter_index a:hover,
#outer #main li.download ul li a:hover,
#outer #main li.chapter ul li a:hover,
#outer #main .dropdown ul.menu li a:hover,
#outer #main ul.menu li a:hover,
#outer #main .navigation.actions .expandable a:hover,
#outer #main ul.actions .expandable a:hover,
#outer #main .actions .expandable a:hover {
  background: #ff4a33 !important;
  color: #0c0b0b !important;
  box-shadow: none !important;
  transform: none !important;
}

#outer #main .actions .expandable form,
#outer #main .actions .expandable fieldset,
#outer #main .actions .expandable dl,
#outer #main .actions .expandable dd,
#outer #main .actions .expandable dt,
#outer #main ul.expandable.secondary form,
#outer #main ul.expandable.secondary fieldset,
#outer #main ul.expandable.secondary dl,
#outer #main #chapter_index form,
#outer #main #chapter_index fieldset,
#outer #main #chapter_index dl,
#outer #main li.chapter ul form,
#outer #main li.chapter form,
#outer #main li.chapter fieldset,
#outer #main li.chapter p,
#outer #main li.chapter div,
#outer #main li.chapter dl,
#outer #main li.chapter dd,
#outer #main #chapter_index p,
#outer #main #chapter_index div {
  display: block !important;
  float: none !important;
  box-sizing: border-box !important;
  width: 100% !important;
  max-width: 100% !important;
  background: transparent !important;
  border: none !important;
  margin: 0 !important;
  padding: 0 !important;
  vertical-align: baseline !important;
}

#outer #main .actions .expandable form p,
#outer #main .actions .expandable form dd,
#outer #main ul.expandable.secondary form p,
#outer #main #chapter_index form p,
#outer #main li.chapter ul form p {
  display: block !important;
  margin: 0 !important;
  padding: 0.7em 1.1em !important;
}

#outer #main .actions .expandable label.landmark,
#outer #main ul.expandable.secondary form label.landmark,
#outer #main #chapter_index form label.landmark {
  display: none !important;
}

#outer #main .actions .expandable select,
#outer #main .actions .expandable input[type="text"],
#outer #main ul.expandable.secondary select,
#outer #main #chapter_index select,
#outer #main li.chapter ul select {
  display: block !important;
  box-sizing: border-box !important;
  float: none !important;
  width: 100% !important;
  min-width: 0 !important;
  max-width: 100% !important;
  margin: 0 0 0.6em !important;
  padding: 0.4em 0.5em !important;
  font-size: 0.85em !important;
}

#outer #main .actions .expandable input[type="submit"],
#outer #main .actions .expandable button,
#outer #main ul.expandable.secondary input[type="submit"],
#outer #main #chapter_index input[type="submit"],
#outer #main li.chapter ul input[type="submit"] {
  display: block !important;
  box-sizing: border-box !important;
  float: none !important;
  width: 100% !important;
  margin: 0 !important;
  text-align: center !important;
}

#outer #main .navigation.actions .secondary .submit,
#outer #main .navigation.actions .secondary span.actions,
#outer #main .navigation.actions .secondary .submit.actions,
#outer #main #chapter_index .submit,
#outer #main #chapter_index span.actions {
  display: block !important;
  box-sizing: border-box !important;
  float: none !important;
  width: 100% !important;
  height: auto !important;
  background: transparent !important;
  border: none !important;
  margin: 0 !important;
  padding: 0 !important;
  text-align: left !important;
}

#outer #main p.narrow-shown,
#outer #main .narrow-shown.actions {
  clear: both !important;
  background: transparent !important;
  border: none !important;
  margin: 0.8em 0 1em !important;
  padding: 0 !important;
  text-align: center !important;
}

#outer #main .narrow-shown a,
#outer #main p.narrow-shown a,
#outer #main a#go_to_filters,
#outer #main a#go_to_sort_and_filter {
  visibility: visible !important;
  width: auto !important;
  max-width: 100% !important;
  clip: auto !important;
  text-indent: 0 !important;
  opacity: 1 !important;
  margin: 0 auto !important;
}

#outer #main #leave_filters,
#outer #main .filters #leave_filters,
#outer #main a#leave_filters {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  box-shadow: none !important;
  margin: 0 !important;
  padding: 0 !important;
  font-size: 0 !important;
  line-height: 0 !important;
}

#outer #main a.bookmark_form_placement_close[style*="display: none"],
#outer #main a.bookmark_form_placement_close[style*="display:none"] {
  display: none !important;
}

#outer #main fieldset,
#outer #main form dl,
#outer #main fieldset fieldset,
#outer #main fieldset dl dl,
#outer #main form dl dt,
#outer #main form dl dd,
#outer #main dd.hideme,
#outer #main .toggled form,
#outer #main .dynamic form,
#outer #main form blockquote.userstuff {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  box-sizing: border-box !important;
  max-width: 100% !important;
}

#outer #main > form,
#outer #main > .wrapper > form,
#outer #main form.post,
#outer #main form.verbose,
#outer #main form.search,
#outer #main form.simple,
#outer #main #work-form,
#outer #main #bookmark-form,
#outer #main #work-search-form,
#outer #main #bookmark-search-form,
#outer #main #tag-search-form,
#outer #main #people-search-form {
  box-sizing: border-box !important;
  max-width: 52em !important;
}

#outer #main .filters,
#outer #main #work-filters,
#outer #main #bookmark-filters,
#outer #main #inbox-filters,
#outer #main form.filters,
#outer #main .dynamic form,
#outer #main form.new_comment,
#outer #main li.blurb form,
#outer #main ul.expandable.secondary form,
#outer #main #chapter_index form,
#outer #main .listbox form,
#outer #main .actions form,
#outer #footer form {
  max-width: 100% !important;
}

#outer #main form.post,
#outer #main form.verbose,
#outer #main #work-form,
#outer #main > form.post,
#outer #main > form.verbose {
  box-sizing: border-box !important;
  width: 100% !important;
  max-width: none !important;
  margin-left: auto !important;
  margin-right: auto !important;
}

#outer #main form.post > fieldset,
#outer #main form.verbose > fieldset,
#outer #main form.post fieldset > dl,
#outer #main form.verbose fieldset > dl {
  box-sizing: border-box !important;
  width: 100% !important;
  max-width: none !important;
}

#outer #main form.post > fieldset,
#outer #main form.verbose > fieldset {
  margin: 0 0 2.2em !important;
  padding: 1.2em 0 0 !important;
  border-top: 3px solid rgba(229,184,92,.6) !important;
}

#outer #main form.post fieldset fieldset,
#outer #main form.verbose fieldset fieldset {
  margin: 0.8em 0 0.6em !important;
  padding: 0.4em 0 0.2em 1.2em !important;
  border-top: none !important;
  border-left: 3px solid rgba(229,184,92,.3) !important;
}

#outer #main fieldset legend,
#outer #main form legend {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  padding: 0 0.4em 0.3em 0 !important;
  margin: 0 0 0.5em !important;
  color: #efe4d0 !important;
  font-family: Unbounded,"Arial Black","Helvetica Neue",Arial,sans-serif !important;
  font-weight: 700 !important;
  font-size: 22px !important;
  letter-spacing: -.01em !important;
  text-transform: none !important;
}

#outer #main fieldset legend .action,
#outer #main fieldset legend .action:link,
#outer #main fieldset legend .action:visited {
  display: inline-block !important;
  font-weight: 700 !important;
  font-size: 11px !important;
  line-height: 1.3 !important;
  font-family: "JetBrains Mono","SF Mono",Menlo,Consolas,"Courier New",monospace !important;
  margin-left: 0.8em !important;
  vertical-align: middle !important;
}

#outer #main form:not(.filters):not(#work-filters):not(#bookmark-filters):not(#inbox-filters):not([id^="comment_for"]) dl {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: flex-start !important;
  margin: 0.8em 0 !important;
}

#outer #main form:not(.filters):not(#work-filters):not(#bookmark-filters):not(#inbox-filters):not([id^="comment_for"]) dl > dt {
  flex: 0 0 180px !important;
  float: none !important;
  clear: none !important;
  box-sizing: border-box !important;
  width: 180px !important;
  max-width: 180px !important;
  min-width: 0 !important;
  margin: 0 !important;
  padding: 0.8em 24px 0 0 !important;
  text-align: left !important;
  overflow-wrap: anywhere !important;
}

#outer #main form:not(.filters):not(#work-filters):not(#bookmark-filters):not(#inbox-filters):not([id^="comment_for"]) dl > dd {
  flex: 1 1 60% !important;
  float: none !important;
  box-sizing: border-box !important;
  width: auto !important;
  min-width: 0 !important;
  margin: 0 !important;
  padding-top: 0.15em !important;
}

#outer #main form:not(.filters) dl dt:not(.landmark):not(.heading),
#outer #main form:not(.filters) dl dt:not(.landmark):not(.heading) label {
  font-family: "JetBrains Mono","SF Mono",Menlo,Consolas,"Courier New",monospace !important;
  font-weight: 700 !important;
  font-size: 11px !important;
  letter-spacing: 0.14em !important;
  line-height: 1.6 !important;
  text-transform: uppercase !important;
  color: #b9ad98 !important;
}

#outer #main form:not(.filters) dl dt:not(.landmark):not(.heading) label {
  font-size: 1em !important;
}

#outer #main form dl dd {
  border-color: rgba(229,184,92,.3) !important;
}

#outer #main form dl dd label,
#outer #main form dl dd li,
#outer #main form dl dd p,
#outer #main form dl dd span {
  color: #efe4d0 !important;
}

#outer #main input[type="text"],
#outer #main input[type="password"],
#outer #main input[type="email"],
#outer #main input[type="url"],
#outer #main input[type="search"],
#outer #main input[type="tel"],
#outer #main input[type="number"],
#outer #main input[type="date"],
#outer #main input[type="datetime-local"],
#outer #main textarea,
#outer #main select,
#outer #main .navigation select,
#outer #main .actions select,
#outer #main textarea.comment_form,
#outer #main textarea.observe_textlength,
#outer #main input[type="file"] {
  box-sizing: border-box !important;
  max-width: 100% !important;
  background-image: none !important;
  border-radius: 0 !important;
  background: #0c0b0b !important;
  border: 1px solid rgba(229,184,92,.6) !important;
  color: #efe4d0 !important;
  font-family: "Space Grotesk","Helvetica Neue",Helvetica,Arial,sans-serif !important;
  font-size: 14px !important;
  padding: 8px 10px !important;
  box-shadow: none !important;
}

#outer #main textarea {
  font-family: "Space Grotesk","Helvetica Neue",Helvetica,Arial,sans-serif !important;
  font-size: 1em !important;
  line-height: 1.6 !important;
}

#outer #main select {
  padding-right: 1.8em !important;
}

#outer #main select option,
#outer #main select optgroup {
  background: #151313 !important;
  color: #efe4d0 !important;
}

#outer #main input:focus,
#outer #main textarea:focus,
#outer #main select:focus,
#outer #main input:active,
#outer #main textarea:active,
#outer #main select:active {
  background-image: none !important;
  background: #0c0b0b !important;
  border-color: #ff4a33 !important;
  outline: none !important;
}

#outer #main input.number {
  width: 4.5em !important;
}

#outer #main input[type="checkbox"],
#outer #main input[type="radio"] {
  appearance: none !important;
  -webkit-appearance: none !important;
  -moz-appearance: none !important;
  position: relative !important;
  display: inline-block !important;
  box-sizing: border-box !important;
  flex: 0 0 auto !important;
  width: 14px !important;
  height: 14px !important;
  min-width: 14px !important;
  min-height: 14px !important;
  max-width: 14px !important;
  max-height: 14px !important;
  margin: 0 0.5em 0 0 !important;
  padding: 0 !important;
  border: 1px solid rgba(229,184,92,.6) !important;
  background: #0c0b0b !important;
  color: #efe4d0 !important;
  vertical-align: middle !important;
  cursor: pointer !important;
  box-shadow: none !important;
}

#outer #main input[type="radio"] {
  border-radius: 50% !important;
}

#outer #main input[type="checkbox"]:checked,
#outer #main input[type="radio"]:checked {
  background: #ff4a33 !important;
  border-color: #ff4a33 !important;
}

#outer #main input[type="checkbox"]:checked:after,
#outer #main input[type="radio"]:checked:after {
  content: none !important;
}

#outer #main input[type="file"]::file-selector-button,
#outer #main input[type="file"]::-webkit-file-upload-button {
  appearance: none !important;
  -webkit-appearance: none !important;
  margin-right: 0.9em !important;
  cursor: pointer !important;
  background: transparent !important;
  border: 0 !important;
  border-bottom: 2px solid transparent !important;
  box-shadow: none !important;
  color: #efe4d0 !important;
  font-weight: 700 !important;
  font-size: 11px !important;
  line-height: 1.3 !important;
  font-family: "JetBrains Mono","SF Mono",Menlo,Consolas,"Courier New",monospace !important;
  letter-spacing: .16em !important;
  text-transform: uppercase !important;
  padding: 4px 0 !important;
  transform: none !important;
}

#outer #main input[type="file"]::file-selector-button:hover,
#outer #main input[type="file"]::-webkit-file-upload-button:hover {
  background: transparent !important;
  border-bottom-color: #ff4a33 !important;
  color: #ff4a33 !important;
}

#outer #main .post .meta dd ul li,
#outer #main dd.warning ul li,
#outer #main dd.category ul li,
#outer #main dd.permissions ul li,
#outer #main dd fieldset ul li {
  display: block !important;
  margin: 0.3em 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
}

#outer #main fieldset .submit,
#outer #main fieldset p.submit,
#outer #main p.submit.actions {
  margin: 0.6em 0 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
}

#outer #main .required,
#outer #main dt.required,
#outer #main dt.required label,
#outer #main label.required,
#outer #main span.required,
#outer #main legend.required,
#outer #main form:not(.filters) dl dt.required:not(.landmark):not(.heading),
#outer #main form:not(.filters) dl dt.required:not(.landmark):not(.heading) label,
#outer #main form:not(.filters) dl dt:not(.landmark):not(.heading) label.required,
#outer #main form:not(.filters) dl dt:not(.landmark):not(.heading) span.required {
  color: #ff4a33 !important;
}

#outer #main dd.required,
#outer #main dd.required label,
#outer #main dd.required p,
#outer #main dd.required li,
#outer #main dd.required span,
#outer #main .required .autocomplete {
  color: #efe4d0 !important;
  font-weight: normal !important;
}

#outer #main p.required.notice,
#outer #main p.notice.required {
  display: inline-block !important;
  float: none !important;
  clear: both !important;
  width: auto !important;
  background: rgba(226,51,31,.14) !important;
  border: none !important;
  border-left: 3px solid #ff4a33 !important;
  color: #ff4a33 !important;
  font-family: "JetBrains Mono","SF Mono",Menlo,Consolas,"Courier New",monospace !important;
  font-weight: 700 !important;
  font-size: 11px !important;
  letter-spacing: 0.14em !important;
  text-transform: uppercase !important;
  margin: 0.2em 0 1.2em !important;
  padding: 0.6em 1em !important;
}

#outer #main form p.note,
#outer #main form p.footnote,
#outer #main form p.important.footnote,
#outer #main form .rtf-html-instructions,
#outer #main p.character_counter,
#outer #main .character_counter,
#outer #main .character_counter .value,
#outer #main form dd p.informational,
#outer #main p.footnote {
  background: transparent !important;
  border: none !important;
  color: #b9ad98 !important;
  font-family: "Space Grotesk","Helvetica Neue",Helvetica,Arial,sans-serif !important;
  font-size: 0.8em !important;
  font-weight: normal !important;
  line-height: 1.6 !important;
}

#outer #main p.character_counter {
  margin: 0.3em 0 0.7em !important;
  padding: 0 !important;
  font-family: "JetBrains Mono","SF Mono",Menlo,Consolas,"Courier New",monospace !important;
  letter-spacing: 0.12em !important;
  text-transform: uppercase !important;
  text-align: right !important;
}

#outer #main dd span.error,
#outer #main dt span.error,
#outer #main p span.error,
#outer #main dd.required span.error,
#outer #main .LV_invalid {
  color: #ff4a33 !important;
  background: transparent !important;
}

#outer #main .LV_invalid_field,
#outer #main input.LV_invalid_field,
#outer #main textarea.LV_invalid_field {
  border-color: #ff4a33 !important;
}

#outer .LV_validation_message,
#outer #main .LV_validation_message,
#outer span.LV_validation_message,
#outer .LV_validation_message.LV_valid,
#outer #main .LV_validation_message.LV_valid,
#outer .LV_valid {
  display: none !important;
  background: transparent !important;
  border: none !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer .LV_validation_message.LV_invalid,
#outer #main .LV_validation_message.LV_invalid {
  display: block !important;
  position: static !important;
  float: none !important;
  clear: both !important;
  box-sizing: border-box !important;
  width: auto !important;
  max-width: 100% !important;
  background: rgba(226,51,31,.14) !important;
  border: none !important;
  border-left: 3px solid #ff4a33 !important;
  color: #ff4a33 !important;
  font-family: "JetBrains Mono","SF Mono",Menlo,Consolas,"Courier New",monospace !important;
  font-weight: 700 !important;
  font-size: 0.8em !important;
  letter-spacing: 0.14em !important;
  line-height: 1.5 !important;
  text-align: left !important;
  text-transform: uppercase !important;
  margin: 0.4em 0 0 !important;
  padding: 0.5em 0.9em !important;
}

#outer .LV_validation_message:before,
#outer .LV_validation_message:after,
#outer #main .LV_validation_message:before,
#outer #main .LV_validation_message:after {
  content: none !important;
  display: none !important;
  border: none !important;
}

#outer .LV_validation_message:empty {
  display: none !important;
}

#outer #main ul.autocomplete {
  background: transparent !important;
  border: none !important;
  margin: 0 !important;
  padding: 0 !important;
  list-style: none !important;
}

#outer #main .autocomplete li.added,
#outer #main .autocomplete li.added.tag,
#outer #main li.added.tag {
  display: inline-block !important;
  float: none !important;
  background: #1c1919 !important;
  border: 1px solid rgba(229,184,92,.6) !important;
  box-shadow: none !important;
  color: #efe4d0 !important;
  font-family: "JetBrains Mono","SF Mono",Menlo,Consolas,"Courier New",monospace !important;
  font-size: 0.82em !important;
  letter-spacing: 0.04em !important;
  line-height: 1.5 !important;
  margin: 0 0.4em 0.4em 0 !important;
  padding: 0.25em 0.7em !important;
}

#outer #main .autocomplete li.added .delete,
#outer #main .autocomplete li.added span.delete,
#outer #main .autocomplete li.added .delete a {
  display: inline !important;
  background: transparent !important;
  border: none !important;
  color: #ff4a33 !important;
  font-weight: 700 !important;
  text-decoration: none !important;
  margin: 0 0 0 0.45em !important;
  padding: 0 !important;
}

#outer #main .autocomplete li.input {
  display: block !important;
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
}

#outer #main .autocomplete input,
#outer #main .autocomplete li.input input {
  min-width: 10em !important;
}

.autocomplete .dropdown,
.autocomplete div.dropdown,
div.autocomplete.dropdown,
#outer #main .autocomplete .dropdown {
  box-sizing: border-box !important;
  max-width: 100% !important;
  background: #151313 !important;
  background-image: none !important;
  border: 1px solid rgba(229,184,92,.6) !important;
  box-shadow: 0 8px 24px rgba(0,0,0,.6) !important;
  border-radius: 0 !important;
  overflow: hidden !important;
}

.autocomplete .dropdown ul,
.autocomplete div.dropdown ul,
.autocomplete.dropdown ul,
div.autocomplete.dropdown ul {
  background: transparent !important;
  border: none !important;
  color: #efe4d0 !important;
  margin: 0 !important;
  padding: 0 !important;
  list-style: none !important;
}

.autocomplete .dropdown ul li,
.autocomplete div.dropdown ul li.odd,
.autocomplete div.dropdown ul li.even,
.autocomplete.dropdown ul li,
div.autocomplete.dropdown ul li.odd,
div.autocomplete.dropdown ul li.even {
  display: block !important;
  background: transparent !important;
  color: #efe4d0 !important;
  margin: 0 !important;
  padding: 0.4em 0.9em !important;
  font-weight: 500 !important;
  font-size: 12px !important;
  line-height: 1.5 !important;
  font-family: "Space Grotesk","Helvetica Neue",Helvetica,Arial,sans-serif !important;
  letter-spacing: 0 !important;
  text-transform: none !important;
  cursor: pointer !important;
}

.autocomplete .dropdown ul li:hover,
.autocomplete .dropdown ul li.selected,
.autocomplete div.dropdown li.selected,
.autocomplete.dropdown ul li:hover,
.autocomplete.dropdown ul li.selected,
div.autocomplete.dropdown ul li.selected,
#outer #main .autocomplete .dropdown ul li:hover,
#outer #main .autocomplete .dropdown ul li.selected {
  background: #ff4a33 !important;
  background-image: none !important;
  color: #0c0b0b !important;
}

.autocomplete .dropdown p.notice,
.autocomplete div.dropdown .notice,
.autocomplete.dropdown p.notice,
.autocomplete .notice {
  background: transparent !important;
  border: none !important;
  margin: 0 !important;
  padding: 0.4em 0.9em !important;
  color: #b9ad98 !important;
  font-size: 0.85em !important;
}

#outer #main .tox-tinymce {
  border: 1px solid rgba(229,184,92,.6) !important;
  border-radius: 0 !important;
}

#outer #main .tox .tox-toolbar,
#outer #main .tox .tox-toolbar__overflow,
#outer #main .tox .tox-toolbar__primary,
#outer #main .tox .tox-toolbar-overlord,
#outer #main .tox .tox-menubar,
#outer #main .tox .tox-statusbar,
#outer #main .tox .tox-edit-area,
#outer #main .tox:not([dir="rtl"]) {
  background: #151313 !important;
  background-image: none !important;
  border-color: rgba(229,184,92,.3) !important;
}

#outer #main .tox .tox-toolbar__group,
#outer #main .tox .tox-edit-area {
  border-color: rgba(229,184,92,.3) !important;
}

#outer #main .tox .tox-tbtn {
  background: transparent !important;
  border: none !important;
  border-radius: 0 !important;
  color: #efe4d0 !important;
  margin: 2px 0 3px !important;
  padding: 0 !important;
  width: 32px !important;
  height: 32px !important;
  opacity: 1 !important;
}

#outer #main .tox .tox-tbtn svg {
  fill: #efe4d0 !important;
}

#outer #main .tox .tox-tbtn:hover,
#outer #main .tox .tox-tbtn:focus {
  background: #1c1919 !important;
  border: none !important;
  color: #efe4d0 !important;
}

#outer #main .tox .tox-tbtn--enabled,
#outer #main .tox .tox-tbtn--enabled:hover,
#outer #main .tox .tox-tbtn:active {
  background: #ff4a33 !important;
  color: #0c0b0b !important;
}

#outer #main .tox .tox-tbtn--enabled svg,
#outer #main .tox .tox-tbtn--enabled:hover svg,
#outer #main .tox .tox-tbtn:active svg {
  fill: #0c0b0b !important;
}

#outer #main .tox .tox-tbtn--disabled svg,
#outer #main .tox .tox-tbtn--disabled:hover svg,
#outer #main .tox .tox-tbtn__select-chevron svg {
  fill: #b9ad98 !important;
}

#outer #main .tox .tox-statusbar a,
#outer #main .tox .tox-statusbar__path-item,
#outer #main .tox .tox-statusbar__wordcount {
  color: #b9ad98 !important;
}

#outer #main .tox .tox-statusbar__resize-handle svg {
  fill: #b9ad98 !important;
}

#outer .mce-panel,
#outer .mce-toolbar,
#outer .mce-btn,
#outer .mce-menubar,
#outer .mce-statusbar,
#outer .mce-edit-area {
  background: #151313 !important;
  background-image: none !important;
  border-color: rgba(229,184,92,.3) !important;
}

#outer .mce-btn button,
#outer .mce-btn:hover,
#outer .mce-menubtn button {
  color: #efe4d0 !important;
  background: transparent !important;
  border: none !important;
}

#outer #main #feedback,
#outer #main .feedback,
#outer #main #feedback div,
#outer #main #comments_placeholder,
#outer #main #add_comment,
#outer #main #add_comment_placeholder,
#outer #main .comment_form,
#outer #main .commentbox,
#outer #main .odd,
#outer #main .even,
#outer #main .dynamic,
#outer #main .dynamic form,
#outer #main .dynamic .toggled,
#outer #main .toggled form,
#outer #main form.comment,
#outer #main form.new_comment,
#outer #main .comment.form,
#outer #main .inbox .comment {
  clear: both !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
}

#outer #main #feedback,
#outer #main .feedback {
  margin: 50px 0 0 !important;
  padding-top: 12px !important;
  border-top: 3px solid rgba(229,184,92,.6) !important;
}

#outer #main #kudos,
#outer #main div#kudos {
  background: transparent !important;
  border: none !important;
  margin: 1.8em 0 1.2em !important;
  padding: 0 !important;
}

#outer #main p.kudos,
#outer #main #kudos p.kudos,
#outer #main #feedback p.kudos,
#outer #main .feedback p.kudos {
  min-height: 0 !important;
  box-sizing: border-box !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  max-width: 640px !important;
  margin: 30px auto 0 !important;
  padding: 0 !important;
  color: #b9ad98 !important;
  font-family: "Space Grotesk","Helvetica Neue",Helvetica,Arial,sans-serif !important;
  font-size: 14px !important;
  line-height: 1.55 !important;
}

#outer #main p.kudos:before,
#outer #main #kudos p.kudos:before {
  content: none !important;
}

#outer #main p.kudos a,
#outer #main p.kudos a:link,
#outer #main p.kudos a:visited,
#outer #main #kudos p.kudos a,
#outer #main #kudos p.kudos a:link,
#outer #main #kudos p.kudos a:visited,
#outer #main .kudos_expander {
  background: none !important;
  border: none !important;
  box-shadow: none !important;
  padding: 0 !important;
  color: #efe4d0 !important;
  font-family: "Space Grotesk","Helvetica Neue",Helvetica,Arial,sans-serif !important;
  font-weight: 700 !important;
  font-size: 14px !important;
  letter-spacing: 0 !important;
  text-transform: none !important;
  text-decoration: none !important;
  cursor: pointer !important;
}

#outer #main p.kudos a:hover,
#outer #main p.kudos a:focus,
#outer #main #kudos p.kudos a:hover,
#outer #main .kudos_expander:hover {
  color: #ff4a33 !important;
  text-decoration: underline !important;
  background: transparent !important;
}

#outer #main #comments_placeholder,
#outer #main #feedback #comments_placeholder,
#outer #main #add_comment_placeholder,
#outer #main #feedback #add_comment_placeholder,
#outer #main #feedback > ol.thread,
#outer #main #feedback > .thread,
#outer #main #bookmark_form_placement,
#outer #main #collection_item_form_placement {
  box-sizing: border-box !important;
  max-width: 640px !important;
  margin-left: auto !important;
  margin-right: auto !important;
}

#outer #main #comments_placeholder ol.pagination {
  border-top: 1px solid rgba(229,184,92,.3) !important;
}

#outer #main ol.thread,
#outer #main ul.thread,
#outer #main .thread,
#outer #main .thread li,
#outer #main ol.thread li.even,
#outer #main ol.thread li.odd,
#outer #main ul.thread li.even,
#outer #main ul.thread li.odd {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  list-style: none !important;
}

#outer #main ol.thread,
#outer #main ul.thread {
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main ol.thread ol.thread,
#outer #main ul.thread ul.thread {
  margin: 0 !important;
  padding: 0 0 0 20px !important;
  border-left: 3px solid rgba(229,184,92,.3) !important;
}

#outer #main li.comment,
#outer #main div.comment,
#outer #main .inbox li.comment,
#outer #main ol.thread li.comment,
#outer #main ul.thread li.comment,
#outer #main ol.thread li.odd,
#outer #main ol.thread li.even,
#outer #main ul.thread li.odd,
#outer #main ul.thread li.even {
  display: block;
  box-sizing: border-box !important;
  max-width: 100% !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  border-top: 1px solid rgba(229,184,92,.3) !important;
  border-radius: 0 !important;
  margin: 0 !important;
  padding: 16px 0 !important;
  overflow: hidden !important;
}

#outer #main ol.thread > li:first-child > ol.thread,
#outer #main ol.thread li.comment:first-child {
  border-top: none !important;
}

#outer #main li.comment:before,
#outer #main li.comment:after {
  content: none !important;
  display: none !important;
}

#outer #main li.comment h4.heading,
#outer #main li.comment h4.heading.byline,
#outer #main li.comment .byline {
  clear: none !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  color: #efe4d0 !important;
  font-family: "Space Grotesk","Helvetica Neue",Helvetica,Arial,sans-serif !important;
  font-weight: 700 !important;
  font-size: 15px !important;
  letter-spacing: 0 !important;
  text-transform: none !important;
  margin: 0 0 0.7em !important;
  padding: 0 !important;
}

#outer #main li.comment .byline a,
#outer #main li.comment h4.heading a {
  color: #ff4a33 !important;
  font-family: inherit !important;
  font-size: inherit !important;
}

#outer #main li.comment .byline a:hover {
  color: #ff4a33 !important;
  text-decoration: underline !important;
  background: transparent !important;
}

#outer #main li.comment .posted,
#outer #main li.comment .datetime,
#outer #main .comment h4.byline .posted {
  display: block !important;
  float: none !important;
  clear: both !important;
  position: static !important;
  width: auto !important;
  margin: 0.3em 0 0 !important;
  padding: 0 !important;
  text-align: left !important;
  color: #b9ad98 !important;
  font-family: "JetBrains Mono","SF Mono",Menlo,Consolas,"Courier New",monospace !important;
  font-weight: 400 !important;
  font-size: 11px !important;
  letter-spacing: 0.12em !important;
  text-transform: uppercase !important;
}

#outer #main li.comment .icon,
#outer #main div.comment .icon,
#outer #main .inbox .icon {
  display: flex !important;
  align-items: center !important;
  justify-content: center !important;
  float: left !important;
  box-sizing: border-box !important;
  width: 56px !important;
  height: 56px !important;
  margin: 0 1em 0.6em 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: 1px solid rgba(229,184,92,.3) !important;
  overflow: hidden !important;
}

#outer #main li.comment .icon img,
#outer #main div.comment .icon img,
#outer #main .inbox .icon img {
  display: block !important;
  width: auto !important;
  height: auto !important;
  max-width: 100% !important;
  max-height: 100% !important;
  border: none !important;
}

#outer #main li.comment blockquote.userstuff,
#outer #main li.comment .userstuff,
#outer #main li.comment .userstuff p {
  overflow: hidden !important;
  background: transparent !important;
  border: none !important;
  margin: 0 !important;
  padding: 0 !important;
  font-style: normal !important;
  font-family: "Space Grotesk","Helvetica Neue",Helvetica,Arial,sans-serif !important;
  color: #efe4d0 !important;
  font-size: 15px !important;
  line-height: 1.65 !important;
}

#outer #main li.comment > ul.actions,
#outer #main li.comment ul.actions,
#outer #main div.comment > ul.actions,
#outer #main .inbox li ul.actions {
  display: flex !important;
  flex-wrap: wrap !important;
  column-gap: 6px !important;
  align-items: center !important;
  clear: both !important;
  background: transparent !important;
  border: none !important;
  margin: 1em 0 0 !important;
  padding: 0 !important;
}

#outer #main li.comment ul.actions li,
#outer #main .inbox ul.actions li {
  display: block !important;
  float: none !important;
  margin: 0 18px 6px 0 !important;
  padding: 0 !important;
}

#outer #main li.comment ul.actions a,
#outer #main li.comment ul.actions label,
#outer #main li.comment ul.actions .unread,
#outer #main li.comment ul.actions .replied,
#outer #main li.comment ul.actions .frozen,
#outer #main .inbox ul.actions a,
#outer #main .inbox ul.actions label,
#outer #main .inbox ul.actions .unread,
#outer #main .inbox ul.actions .replied,
#outer #main ol.comment.index ul.actions a,
#outer #main ol.comment.index ul.actions label {
  display: inline-flex !important;
  align-items: center !important;
  justify-content: center !important;
  box-sizing: border-box !important;
  vertical-align: middle !important;
}

#outer #main .comment .actions .unread,
#outer #main .comment .actions .replied,
#outer #main .comment .actions .frozen,
#outer #main li.comment .unread,
#outer #main li.comment .replied,
#outer #main span.unread,
#outer #main span.replied,
#outer #main .actions span.unread,
#outer #main .actions .replied,
#outer #main .actions .frozen,
#outer #main .actions span.defaulted {
  display: inline-block !important;
  box-sizing: border-box !important;
  background: transparent !important;
  background-image: none !important;
  border: 1px solid rgba(229,184,92,.6) !important;
  box-shadow: none !important;
  border-radius: 0 !important;
  color: #efe4d0 !important;
  font-family: "JetBrains Mono","SF Mono",Menlo,Consolas,"Courier New",monospace !important;
  font-weight: 700 !important;
  font-size: 11px !important;
  letter-spacing: 0.14em !important;
  line-height: 1.4 !important;
  text-transform: uppercase !important;
  margin: 0 !important;
  padding: 0.4em 0.8em !important;
  vertical-align: middle !important;
}

#outer #main .comment .actions .replied,
#outer #main li.comment .replied,
#outer #main span.replied,
#outer #main .actions .replied {
  color: #ff4a33 !important;
  border-color: #ff4a33 !important;
}

#outer #main li.comment ul.actions label,
#outer #main .inbox ul.actions label,
#outer #main form.inbox ul.actions label,
#outer #main ol.comment.index ul.actions label,
#outer #main .comment.index li ul.actions label {
  float: none !important;
  cursor: pointer !important;
  margin: 0 !important;
  background: transparent !important;
  border: 0 !important;
  border-bottom: 2px solid transparent !important;
  box-shadow: none !important;
  color: #efe4d0 !important;
  font-weight: 700 !important;
  font-size: 11px !important;
  line-height: 1.3 !important;
  font-family: "JetBrains Mono","SF Mono",Menlo,Consolas,"Courier New",monospace !important;
  letter-spacing: .16em !important;
  text-transform: uppercase !important;
  padding: 4px 0 !important;
  transform: none !important;
}

#outer #main li.comment ul.actions label:hover,
#outer #main .inbox ul.actions label:hover,
#outer #main ol.comment.index ul.actions label:hover {
  background: transparent !important;
  border-bottom-color: #ff4a33 !important;
  color: #ff4a33 !important;
}

#outer #main li.comment ul.actions label input[type="checkbox"],
#outer #main .inbox ul.actions label input[type="checkbox"],
#outer #main ol.comment.index ul.actions label input[type="checkbox"] {
  flex: 0 0 auto !important;
  width: 12px !important;
  height: 12px !important;
  min-width: 12px !important;
  max-width: 12px !important;
  min-height: 12px !important;
  max-height: 12px !important;
  margin: 0 0.6em 0 0 !important;
  padding: 0 !important;
  vertical-align: middle !important;
}

#outer #main div.comment,
#outer #main .inbox li {
  overflow: hidden !important;
}

#outer #main .post.comment,
#outer #main div.post.comment,
#outer #main #add_comment_placeholder .post.comment {
  display: block !important;
  box-sizing: border-box !important;
  float: none !important;
  clear: both !important;
  width: auto !important;
  background-image: none !important;
  border-radius: 0 !important;
  margin: 30px 0 !important;
  padding: 16px 0 0 !important;
  background: transparent !important;
  border: 0 !important;
  border-top: 3px solid rgba(229,184,92,.6) !important;
  box-shadow: none !important;
}

#outer #main .post.comment form,
#outer #main .post.comment fieldset,
#outer #main form.new_comment fieldset,
#outer #main .comment_form fieldset,
#outer #main .post.comment dl,
#outer #main .post.comment dd,
#outer #main .post.comment dt {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  border-radius: 0 !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main .post.comment legend,
#outer #main form.new_comment legend {
  position: absolute !important;
  width: 1px !important;
  height: 1px !important;
  margin: -1px !important;
  padding: 0 !important;
  border: none !important;
  overflow: hidden !important;
  clip: rect(1px, 1px, 1px, 1px) !important;
}

#outer #main .post.comment dl,
#outer #main .post.comment dt,
#outer #main .post.comment dd {
  display: block !important;
  float: none !important;
  clear: none !important;
  width: auto !important;
  max-width: none !important;
  flex: none !important;
}

#outer #main .post.comment dd {
  margin: 0 0 0.7em !important;
}

#outer #main .post.comment h4.heading,
#outer #main .post.comment > form > fieldset > h4.heading {
  display: block !important;
  background: transparent !important;
  border: none !important;
  margin: 0 0 0.5em !important;
  padding: 0 !important;
  font-family: "Space Grotesk","Helvetica Neue",Helvetica,Arial,sans-serif !important;
  font-weight: 700 !important;
  font-size: 13px !important;
  letter-spacing: 0 !important;
  text-transform: none !important;
}

#outer #main .post.comment h4.heading .byline {
  color: #ff4a33 !important;
}

#outer #main .post.comment p,
#outer #main .post.comment p.footnote {
  box-sizing: border-box !important;
  width: auto !important;
  float: none !important;
  background: transparent !important;
  border: none !important;
  margin: 0 0 0.5em !important;
  padding: 0 !important;
}

#outer #main .post.comment p.footnote,
#outer #main .post.comment p.character_counter {
  font-family: "JetBrains Mono","SF Mono",Menlo,Consolas,"Courier New",monospace !important;
  font-size: 0.78em !important;
  letter-spacing: 0.12em !important;
  text-transform: uppercase !important;
  color: #b9ad98 !important;
}

#outer #main .post.comment textarea,
#outer #main .comment_form textarea,
#outer #main textarea.comment_form,
#outer #main textarea.observe_textlength {
  display: block !important;
  box-sizing: border-box !important;
  width: 100% !important;
  min-height: 9em !important;
  margin: 0.5em 0 0 !important;
}

#outer #main .post.comment input[type="text"],
#outer #main .post.comment input[type="email"] {
  box-sizing: border-box !important;
  width: 100% !important;
  max-width: 24em !important;
}

#outer #main .post.comment p.submit,
#outer #main .post.comment p.submit.actions,
#outer #main form.new_comment p.submit,
#outer #main form.new_comment p.submit.actions,
#outer #main .comment_form p.submit {
  display: flex !important;
  float: none !important;
  clear: both !important;
  width: auto !important;
  margin: 1em 0 0 !important;
  padding: 0 !important;
  justify-content: flex-start !important;
}

#outer #main .post.comment p.character_counter,
#outer #main .comment_form p.character_counter {
  display: block !important;
  clear: both !important;
  margin: 0.3em 0 0 !important;
  text-align: right !important;
}

#outer #main .dynamic p,
#outer #main .dynamic label,
#outer #main .dynamic .footnote,
#outer #main .dynamic .character_counter,
#outer #main .comment_form ~ p,
#outer #main .observe_textlength ~ span {
  color: #efe4d0 !important;
}

#outer #main #inbox-filters,
#outer #main .inbox .filters {
  background: transparent !important;
  border: none !important;
  border-bottom: 1px solid rgba(229,184,92,.3) !important;
  margin: 0 0 1.4em !important;
  padding: 0 0 1em !important;
}

#outer #main fieldset.actions,
#outer #main form.inbox fieldset.actions {
  box-sizing: border-box !important;
  max-width: 100% !important;
  background: transparent !important;
  border: none !important;
  border-top: 1px solid rgba(229,184,92,.3) !important;
  margin: 1.2em 0 !important;
  padding: 1em 0 0 !important;
}

#outer #main fieldset.actions ul,
#outer #main form.inbox fieldset.actions ul {
  display: flex !important;
  flex-wrap: wrap !important;
  column-gap: 6px !important;
  align-items: center !important;
  margin: 0 !important;
  padding: 0 !important;
  list-style: none !important;
}

#outer #main fieldset.actions ul li,
#outer #main form.inbox fieldset.actions ul li {
  display: block !important;
  float: none !important;
  margin: 0 18px 6px 0 !important;
  padding: 0 !important;
}

#outer #main fieldset.actions legend,
#outer #main form.inbox fieldset.actions legend {
  font-family: "JetBrains Mono","SF Mono",Menlo,Consolas,"Courier New",monospace !important;
  font-weight: 700 !important;
  font-size: 11px !important;
  letter-spacing: 0.14em !important;
  text-transform: uppercase !important;
  color: #b9ad98 !important;
  margin: 0 0 0.6em !important;
  padding: 0 !important;
}

#outer #main.filtered .filters,
#outer #main .filters,
#outer #main #work-filters,
#outer #main #bookmark-filters,
#outer #main form.filters {
  box-sizing: border-box !important;
  max-width: 100% !important;
  background-image: none !important;
  border-radius: 0 !important;
  color: #efe4d0 !important;
  background: #151313 !important;
  border: 1px solid rgba(229,184,92,.3) !important;
  box-shadow: none !important;
  margin: 0 0 2em !important;
  padding: 18px 20px 22px !important;
}

#outer #main .filters #work-filters,
#outer #main .filters #bookmark-filters,
#outer #main .filters form,
#outer #main.filtered .filters form {
  background: transparent !important;
  border: none !important;
  box-shadow: none !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main .filters dt,
#outer #main .filters dd,
#outer #main .filters h3,
#outer #main .filters h4,
#outer #main .filters h5,
#outer #main .filters p,
#outer #main .filters li,
#outer #main .filters ul,
#outer #main .filters a,
#outer #main .filters .expander,
#outer #main #work-filters dt,
#outer #main #work-filters dd,
#outer #main #work-filters h3,
#outer #main #work-filters h4,
#outer #main #work-filters h5,
#outer #main #work-filters p,
#outer #main #work-filters li,
#outer #main #work-filters ul,
#outer #main #work-filters a,
#outer #main #work-filters .expander,
#outer #main #bookmark-filters dt,
#outer #main #bookmark-filters dd,
#outer #main #bookmark-filters h3,
#outer #main #bookmark-filters h4,
#outer #main #bookmark-filters h5,
#outer #main #bookmark-filters p,
#outer #main #bookmark-filters li,
#outer #main #bookmark-filters ul,
#outer #main #bookmark-filters a,
#outer #main #bookmark-filters .expander {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  color: #efe4d0 !important;
}

#outer #main .filters fieldset,
#outer #main #work-filters fieldset,
#outer #main #bookmark-filters fieldset {
  background: transparent !important;
  border: none !important;
  margin: 0 0 1em !important;
  padding: 0 !important;
}

#outer #main .filters .heading,
#outer #main .filters legend,
#outer #main #work-filters .heading,
#outer #main #work-filters legend,
#outer #main #bookmark-filters .heading,
#outer #main #bookmark-filters legend {
  font-family: Unbounded,"Arial Black","Helvetica Neue",Arial,sans-serif !important;
  font-weight: 700 !important;
  font-size: 22px !important;
  letter-spacing: -.01em !important;
  text-transform: none !important;
  color: #efe4d0 !important;
  margin: 0 0 12px !important;
  padding: 0 !important;
}

#outer #main .filters h3.heading,
#outer #main #work-filters h3.heading,
#outer #main #bookmark-filters h3.heading {
  font-family: "JetBrains Mono","SF Mono",Menlo,Consolas,"Courier New",monospace !important;
  font-weight: 700 !important;
  font-size: 12px !important;
  letter-spacing: 0.18em !important;
  text-transform: uppercase !important;
  color: #ff4a33 !important;
  margin: 22px 0 4px !important;
  padding: 0 !important;
}

#outer #main .filters dt.heading,
#outer #main #work-filters dt.heading,
#outer #main #bookmark-filters dt.heading {
  margin: 14px 0 6px !important;
  padding: 0 0 4px !important;
  border-bottom: 1px solid rgba(229,184,92,.3) !important;
}

#outer #main .filters dt.heading h4.heading,
#outer #main #work-filters dt.heading h4.heading,
#outer #main #bookmark-filters dt.heading h4.heading {
  display: inline !important;
  margin: 0 !important;
  padding: 0 !important;
  border: none !important;
  font-family: "JetBrains Mono","SF Mono",Menlo,Consolas,"Courier New",monospace !important;
  font-weight: 700 !important;
  font-size: 11px !important;
  letter-spacing: 0.14em !important;
  text-transform: uppercase !important;
  color: #efe4d0 !important;
}

#outer #main .filters .expander,
#outer #main #work-filters .expander,
#outer #main #bookmark-filters .expander,
#outer #main .filters dt.filter-toggle,
#outer #main #work-filters dt.filter-toggle,
#outer #main #bookmark-filters dt.filter-toggle {
  display: block !important;
  box-sizing: border-box !important;
  width: 100% !important;
  margin: 0 !important;
  padding: 7px 0 !important;
  background: none !important;
  background-image: none !important;
  border: none !important;
  box-shadow: none !important;
  color: #efe4d0 !important;
  font-family: "JetBrains Mono","SF Mono",Menlo,Consolas,"Courier New",monospace !important;
  font-weight: 700 !important;
  font-size: 11px !important;
  letter-spacing: 0.14em !important;
  text-transform: uppercase !important;
  cursor: pointer !important;
}

#outer #main .filters dt.filter-toggle h4.heading,
#outer #main #work-filters dt.filter-toggle h4.heading,
#outer #main #bookmark-filters dt.filter-toggle h4.heading {
  display: inline !important;
  margin: 0 !important;
  padding: 0 !important;
  border: none !important;
  font: inherit !important;
  letter-spacing: inherit !important;
  text-transform: inherit !important;
  color: inherit !important;
}

#outer #main .filters .expander:after,
#outer #main .filters dt.filter-toggle:after {
  content: " +" !important;
  color: #ff4a33 !important;
  float: right !important;
}

#outer #main .filters .expanded:after,
#outer #main .filters dt.filter-toggle.expanded:after {
  content: " −" !important;
}

#outer #main .filters .expander:hover,
#outer #main .filters dt.filter-toggle:hover {
  color: #ff4a33 !important;
}

#outer #main .filters .expander:not(dt):not(.filter-toggle):after,
#outer #main #work-filters .expander:not(dt):not(.filter-toggle):after,
#outer #main #bookmark-filters .expander:not(dt):not(.filter-toggle):after {
  content: none !important;
}

#outer #main .filters .expander:not(dt):not(.filter-toggle),
#outer #main #work-filters .expander:not(dt):not(.filter-toggle),
#outer #main #bookmark-filters .expander:not(dt):not(.filter-toggle) {
  padding: 0 !important;
  margin: 0 !important;
  width: auto !important;
  display: inline !important;
}

#outer #main .filters dd.expandable,
#outer #main #work-filters dd.expandable,
#outer #main #bookmark-filters dd.expandable {
  margin: 0 0 8px !important;
  padding: 0 0 8px !important;
  border-bottom: 1px solid rgba(229,184,92,.3) !important;
}

#outer #main .filters dd.expandable li,
#outer #main #work-filters dd.expandable li {
  display: flex !important;
  align-items: center !important;
  margin: 0 0 3px !important;
  font-size: 13px !important;
  line-height: 1.4 !important;
}

#outer #main .filters input[type="radio"],
#outer #main .filters input[type="checkbox"],
#outer #main #inbox-filters input[type="radio"],
#outer #main #inbox-filters input[type="checkbox"] {
  position: relative !important;
  opacity: 1 !important;
  clip: auto !important;
  overflow: visible !important;
}

#outer #main .filters .indicator,
#outer #main #inbox-filters .indicator {
  display: none !important;
}

#outer #main .filters label,
#outer #main #inbox-filters label,
#outer #main #work-filters label,
#outer #main #bookmark-filters label {
  color: #efe4d0 !important;
  font-family: "Space Grotesk","Helvetica Neue",Helvetica,Arial,sans-serif !important;
  font-size: 13px !important;
  letter-spacing: 0 !important;
  text-transform: none !important;
  cursor: pointer !important;
  flex: 1 1 auto !important;
}

#outer #main .filters .count,
#outer #main #work-filters .count,
#outer #main .count,
#outer #main span.count {
  color: #b9ad98 !important;
  font-family: "JetBrains Mono","SF Mono",Menlo,Consolas,"Courier New",monospace !important;
  font-size: 11px !important;
}

#outer #main .filters dd.expandable li .count,
#outer #main #work-filters dd.expandable li .count {
  margin-left: auto !important;
  padding-left: 8px !important;
}

#outer #main .filters a,
#outer #main .filters a:link,
#outer #main .filters a:visited,
#outer #main #work-filters a,
#outer #main #bookmark-filters a,
#outer #main #inbox-filters a,
#outer #main .filters .next,
#outer #main .filters .next a {
  color: #efe4d0 !important;
}

#outer #main .filters a:hover,
#outer #main #work-filters a:hover,
#outer #main #bookmark-filters a:hover,
#outer #main .filters .expander:hover {
  color: #ff4a33 !important;
  text-decoration: underline !important;
  background: transparent !important;
}

#outer #main #work-filters input[type="text"],
#outer #main #bookmark-filters input[type="text"],
#outer #main .filters input[type="text"] {
  box-sizing: border-box !important;
  width: 100% !important;
  max-width: 100% !important;
}

#outer #main .filters dl,
#outer #main #work-filters dl,
#outer #main #bookmark-filters dl,
#outer #main #inbox-filters dl {
  display: block !important;
}

#outer #main .filters dl dt,
#outer #main .filters dl dd,
#outer #main #work-filters dl dt,
#outer #main #work-filters dl dd,
#outer #main #bookmark-filters dl dt,
#outer #main #bookmark-filters dl dd,
#outer #main #inbox-filters dl dt,
#outer #main #inbox-filters dl dd {
  float: none !important;
  clear: none !important;
  width: auto !important;
  max-width: 100% !important;
  margin-left: 0 !important;
  padding-left: 0 !important;
  padding-right: 0 !important;
  text-align: left !important;
}

#outer #main .filters dl dt label,
#outer #main #work-filters dl dt label,
#outer #main #bookmark-filters dl dt label,
#outer #main .filters dt.autocomplete.search label,
#outer #main .filters dt.search label,
#outer #main .filters dt.sort label,
#outer #main .filters dt.language label,
#outer #main .filters dl.range dt label {
  display: block !important;
  margin: 10px 0 4px !important;
  font-family: "JetBrains Mono","SF Mono",Menlo,Consolas,"Courier New",monospace !important;
  font-weight: 700 !important;
  font-size: 11px !important;
  letter-spacing: 0.14em !important;
  text-transform: uppercase !important;
  color: #b9ad98 !important;
}

#outer #main .filters dl.range dt,
#outer #main .filters dl.range dd {
  display: inline-block !important;
  width: 46% !important;
  vertical-align: top !important;
}

#outer #main .filters dl.range dt {
  margin-right: 6% !important;
}

#outer #main .filters dd.submit.actions input[type="submit"],
#outer #main #work-filters dd.submit input[type="submit"] {
  display: block !important;
  width: 100% !important;
  margin: 14px 0 12px !important;
  text-align: center !important;
}

#outer #main .filters .submit.actions,
#outer #main #work-filters .submit.actions {
  border: none !important;
  padding: 0.6em 0 0 !important;
}

#outer #main .filters p.footnote a,
#outer #main #work-filters p.footnote a {
  font-family: "JetBrains Mono","SF Mono",Menlo,Consolas,"Courier New",monospace !important;
  font-weight: 700 !important;
  font-size: 11px !important;
  letter-spacing: 0.14em !important;
  text-transform: uppercase !important;
  color: #b9ad98 !important;
}

#outer #main .filters .symbol.question > span,
#outer #main .filters a.question > span {
  vertical-align: middle !important;
}

#outer #main .filters select,
#outer #main #work-filters select,
#outer #main #bookmark-filters select,
#outer #main select#work_search_sort_column,
#outer #main select#bookmark_search_sort_column,
#outer #main #chapter_index select,
#outer #main select#selected_id,
#outer #main .actions .expandable select,
#outer #main ul.expandable.secondary select,
#outer #main li.chapter ul select {
  appearance: none !important;
  -webkit-appearance: none !important;
  -moz-appearance: none !important;
  box-sizing: border-box !important;
  width: 100% !important;
  max-width: 100% !important;
  background: #0c0b0b !important;
  color: #efe4d0 !important;
  border: 1px solid rgba(229,184,92,.6) !important;
  border-radius: 0 !important;
  cursor: pointer !important;
  font-family: "JetBrains Mono","SF Mono",Menlo,Consolas,"Courier New",monospace !important;
  font-size: 11px !important;
  font-weight: 500 !important;
  letter-spacing: 0.1em !important;
  text-transform: uppercase !important;
  line-height: 1.3 !important;
  padding: 9px 28px 9px 10px !important;
  background-image: linear-gradient(45deg, transparent 50%, #ff4a33 50%), linear-gradient(135deg, #ff4a33 50%, transparent 50%) !important;
  background-position: right 15px top 50%, right 10px top 50% !important;
  background-size: 5px 5px, 5px 5px !important;
  background-repeat: no-repeat !important;
}

#outer #main .filters select:focus,
#outer #main #work-filters select:focus,
#outer #main #bookmark-filters select:focus,
#outer #main select#work_search_sort_column:focus,
#outer #main select#bookmark_search_sort_column:focus,
#outer #main #chapter_index select:focus,
#outer #main select#selected_id:focus,
#outer #main .actions .expandable select:focus,
#outer #main ul.expandable.secondary select:focus,
#outer #main li.chapter ul select:focus,
#outer #main .filters select:hover,
#outer #main #work-filters select:hover,
#outer #main #bookmark-filters select:hover,
#outer #main select#work_search_sort_column:hover,
#outer #main select#bookmark_search_sort_column:hover,
#outer #main #chapter_index select:hover,
#outer #main select#selected_id:hover,
#outer #main .actions .expandable select:hover,
#outer #main ul.expandable.secondary select:hover,
#outer #main li.chapter ul select:hover {
  border-color: #ff4a33 !important;
  color: #ff4a33 !important;
  outline: none !important;
}

#outer #main table,
#outer #main table.index {
  box-sizing: border-box !important;
  width: 100% !important;
  max-width: 100% !important;
  background: transparent !important;
  border: none !important;
  border-top: 3px solid rgba(229,184,92,.6) !important;
  border-collapse: collapse !important;
  color: #efe4d0 !important;
  margin: 0 0 2em !important;
}

#outer #main caption {
  text-align: left !important;
  padding: 0 0 0.6em !important;
  font-family: "JetBrains Mono","SF Mono",Menlo,Consolas,"Courier New",monospace !important;
  font-weight: 700 !important;
  font-size: 11px !important;
  letter-spacing: 0.14em !important;
  text-transform: uppercase !important;
  color: #b9ad98 !important;
}

#outer #main thead,
#outer #main tfoot {
  border-top: none !important;
  border-bottom: 1px solid rgba(229,184,92,.3) !important;
}

#outer #main th,
#outer #main thead td {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  border-bottom: 1px solid rgba(229,184,92,.3) !important;
  padding: 0.7em 0.9em !important;
  color: #b9ad98 !important;
  font-family: "JetBrains Mono","SF Mono",Menlo,Consolas,"Courier New",monospace !important;
  font-weight: 700 !important;
  font-size: 11px !important;
  letter-spacing: 0.14em !important;
  text-transform: uppercase !important;
  text-align: left !important;
}

#outer #main td {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  border-bottom: 1px solid rgba(229,184,92,.3) !important;
  padding: 0.7em 0.9em !important;
  font-size: 0.9em !important;
}

#outer #main tbody tr:hover {
  background: #1c1919 !important;
}

#outer #main tbody tr:hover td {
  background: transparent !important;
}

#outer #main tfoot td {
  border-top: 1px solid rgba(229,184,92,.3) !important;
}

#outer .flash,
#outer #main .notice,
#outer #main .caution,
#outer #main .error,
#outer #main .comment_notice,
#outer #main .kudos_notice,
#outer #main .comment_error,
#outer #main .kudos_error,
#outer #main .alert.flash,
#outer #main .flash.notice,
#outer #main .flash.caution,
#outer #main .flash.error,
#outer #main div.error,
#outer #main form .notice,
#outer .system.messages {
  box-sizing: border-box !important;
  max-width: 100% !important;
  background-image: none !important;
  border-radius: 0 !important;
  color: #efe4d0 !important;
  font-family: "Space Grotesk","Helvetica Neue",Helvetica,Arial,sans-serif !important;
  font-size: 0.95em !important;
  line-height: 1.6 !important;
  margin: 0 0 1.4em !important;
  padding: 0.9em 1.2em !important;
  background: #1c1919 !important;
  border: 1px solid rgba(229,184,92,.3) !important;
  border-left: 3px solid #e5b85c !important;
  box-shadow: none !important;
}

#outer #main .caution,
#outer #main .flash.caution {
  border-left-color: #ff4a33 !important;
}

#outer .flash.error,
#outer .flash.alert,
#outer #main .error,
#outer #main .comment_error,
#outer #main .kudos_error,
#outer #main div.error,
#outer #main .alert.flash {
  background: rgba(226,51,31,.14) !important;
  border-left-color: #ff4a33 !important;
  color: #ff4a33 !important;
}

#outer #main .notice a,
#outer #main .caution a,
#outer #main .error a,
#outer .flash a {
  color: #ff4a33 !important;
  text-decoration: underline !important;
}

#outer #main .error a,
#outer .flash.error a {
  color: #ff4a33 !important;
}

#outer #main .error ul,
#outer #main .error li,
#outer .flash ul,
#outer .flash li {
  background: transparent !important;
  border: none !important;
  color: inherit !important;
}

#outer .flash:empty,
#outer #main .notice:empty,
#outer #main .caution:empty,
#outer #main .error:empty {
  display: none !important;
  border: none !important;
  padding: 0 !important;
}

#outer #main ul.notes {
  box-sizing: border-box !important;
  max-width: 100% !important;
  background-image: none !important;
  border-radius: 0 !important;
  color: #efe4d0 !important;
  margin: 1.2em 0 !important;
  padding: 1em 1.3em !important;
  list-style: none !important;
  background: #1c1919 !important;
  border: 1px solid rgba(229,184,92,.3) !important;
  box-shadow: none !important;
}

#outer #main ul.notes li {
  background: transparent !important;
  border: none !important;
  color: #efe4d0 !important;
  font-family: "Space Grotesk","Helvetica Neue",Helvetica,Arial,sans-serif !important;
  font-size: 0.9em !important;
  line-height: 1.7 !important;
}

#outer #main ul.notes li a,
#outer #main ul.notes li a:link,
#outer #main ul.notes li a:visited {
  color: #ff4a33 !important;
  text-decoration: underline !important;
}

#outer #main ul.notes li a img,
#outer #main ul.notes img.icon {
  border: none !important;
  vertical-align: middle !important;
}

#modal,
#outer #modal,
#outer #tos_prompt,
#outer .tos_prompt,
#outer #tos_prompt .content,
#modal .content {
  background: #151313 !important;
  background-image: none !important;
  color: #efe4d0 !important;
  border: 1px solid rgba(229,184,92,.6) !important;
  box-shadow: 0 8px 24px rgba(0,0,0,.6) !important;
  border-radius: 0 !important;
  font-family: "Space Grotesk","Helvetica Neue",Helvetica,Arial,sans-serif !important;
}

#modal .heading,
#outer #tos_prompt .heading {
  font-family: Unbounded,"Arial Black","Helvetica Neue",Arial,sans-serif !important;
  font-weight: 700 !important;
  text-transform: none !important;
  letter-spacing: -.01em !important;
  border-bottom: 1px solid rgba(229,184,92,.3) !important;
  padding-bottom: 0.5em !important;
  color: #efe4d0 !important;
}

#outer #tos_prompt a,
#modal a {
  color: #ff4a33 !important;
  text-decoration: underline !important;
}

#modal .action,
#modal a.action,
#modal .actions a,
#outer #tos_prompt .actions a,
#outer #tos_prompt input[type="submit"] {
  background: transparent !important;
  border: 0 !important;
  border-bottom: 2px solid transparent !important;
  box-shadow: none !important;
  color: #efe4d0 !important;
  font-weight: 700 !important;
  font-size: 11px !important;
  line-height: 1.3 !important;
  font-family: "JetBrains Mono","SF Mono",Menlo,Consolas,"Courier New",monospace !important;
  letter-spacing: .16em !important;
  text-transform: uppercase !important;
  padding: 4px 0 !important;
  transform: none !important;
  text-decoration: none !important;
}

#outer #main .symbol.question,
#outer #main span.symbol.question,
#outer #main .symbol.question a,
#outer #main a.question,
#outer #main a.help.symbol.question,
#outer #main span.question {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  box-shadow: none !important;
  border-radius: 0 !important;
  color: #efe4d0 !important;
  text-decoration: none !important;
}

#outer #main .symbol.question > span,
#outer #main a.question > span {
  display: inline-block !important;
  background: transparent !important;
  border: 1px solid rgba(229,184,92,.6) !important;
  color: #b9ad98 !important;
  font-family: "JetBrains Mono","SF Mono",Menlo,Consolas,"Courier New",monospace !important;
  font-weight: 700 !important;
  font-size: 0.7em !important;
  line-height: 1.4 !important;
  padding: 0 0.35em !important;
}

#outer #main .symbol.question a:hover > span,
#outer #main a.question:hover > span {
  background: #ff4a33 !important;
  border-color: #ff4a33 !important;
  color: #0c0b0b !important;
}

#outer .symbol img,
#outer span.question img,
#outer .symbol.question a img,
img[src*="lockblue"] {
  filter: grayscale(1) invert(1) sepia(1) saturate(3) hue-rotate(5deg) !important;
}

#outer #main.stats-index > h3.heading,
#outer #main.stats-index > h4.heading,
#outer #main.stats-index > form h3.heading,
#outer #main.stats-index > p label,
#outer #main.stats-index label,
#outer #main.stats-index form label,
#outer #main.stats-index legend,
#outer #main.stats-index .sorting .heading {
  font-family: "JetBrains Mono","SF Mono",Menlo,Consolas,"Courier New",monospace !important;
  font-weight: 700 !important;
  font-size: 11px !important;
  letter-spacing: 0.14em !important;
  text-transform: uppercase !important;
  color: #b9ad98 !important;
  background: transparent !important;
  border: none !important;
  margin: 1.6em 0 0.5em !important;
  padding: 0 !important;
}

#outer #main.stats-index > form,
#outer #main.stats-index > p {
  margin: 0 0 1.2em !important;
}

#outer #stat_chart,
#outer #main #stat_chart,
#outer #main.stats-index #stat_chart {
  display: block !important;
  box-sizing: border-box !important;
  max-width: 100% !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  padding: 0 !important;
  margin: 1.4em 0 2.4em !important;
}

#outer #main #stat_chart svg,
#outer #main.stats-index #stat_chart svg {
  max-width: 100% !important;
  height: auto !important;
}

#outer #stat_chart svg rect[fill="#993333"],
#outer #main #stat_chart svg rect[fill="#993333"] {
  fill: #ff4a33 !important;
}

#outer #stat_chart svg g rect:not([fill="#993333"]):not([fill="#ffffff"]),
#outer #main #stat_chart svg g rect:not([fill="#993333"]):not([fill="#ffffff"]) {
  fill: #e5b85c !important;
}

#outer #stat_chart svg text,
#outer #main #stat_chart svg text {
  fill: #efe4d0 !important;
}

#outer #stat_chart svg > rect,
#outer #main #stat_chart svg > rect,
#outer #stat_chart svg rect[fill="#ffffff"],
#outer #stat_chart svg rect[fill="#FFFFFF"],
#outer #stat_chart svg rect[fill="#fff"],
#outer #stat_chart svg rect[fill="white"],
#outer #stat_chart svg rect[fill="none"] {
  display: none !important;
}

#outer #main.stats-index dl.statistics {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: stretch !important;
  box-sizing: border-box !important;
  width: 100% !important;
  max-width: 100% !important;
  background: transparent !important;
  border: none !important;
  border-top: 3px solid rgba(229,184,92,.6) !important;
  margin: 2em 0 !important;
  padding: 0 !important;
  overflow: visible !important;
}

#outer #main.stats-index dl.statistics dt,
#outer #main.stats-index dl.statistics dt.kudos {
  flex: 1 1 60% !important;
  display: flex !important;
  align-items: center !important;
  float: none !important;
  clear: none !important;
  box-sizing: border-box !important;
  width: auto !important;
  max-width: none !important;
  min-width: 0 !important;
  overflow: visible !important;
  margin: 0 !important;
  padding: 0.8em 1.5em 0.8em 0 !important;
  background: transparent !important;
  border: none !important;
  border-bottom: 1px solid rgba(229,184,92,.3) !important;
  color: #b9ad98 !important;
  font-family: "JetBrains Mono","SF Mono",Menlo,Consolas,"Courier New",monospace !important;
  font-weight: 700 !important;
  font-size: 11px !important;
  letter-spacing: 0.14em !important;
  line-height: 1.3 !important;
  text-align: left !important;
  text-transform: uppercase !important;
}

#outer #main.stats-index dl.statistics dd,
#outer #main.stats-index dl.statistics dd.kudos {
  flex: 0 0 auto !important;
  display: flex !important;
  align-items: center !important;
  justify-content: flex-end !important;
  float: none !important;
  clear: none !important;
  box-sizing: border-box !important;
  width: auto !important;
  min-width: 8em !important;
  overflow: visible !important;
  margin: 0 !important;
  padding: 0.8em 0 !important;
  background: transparent !important;
  border: none !important;
  border-bottom: 1px solid rgba(229,184,92,.3) !important;
  color: #ff4a33 !important;
  font-family: Unbounded,"Arial Black","Helvetica Neue",Arial,sans-serif !important;
  font-weight: 700 !important;
  font-size: 1.7em !important;
  line-height: 1.1 !important;
  text-align: right !important;
}

#outer #main.stats-index .index,
#outer #main.stats-index ul.statistics,
#outer #main.stats-index ul {
  background: transparent !important;
  border: none !important;
  list-style: none !important;
}

#outer #main.stats-index .index li,
#outer #main.stats-index ul ul > li {
  box-sizing: border-box !important;
  width: 100% !important;
  background: transparent !important;
  border: none !important;
  border-bottom: 1px solid rgba(229,184,92,.3) !important;
  margin: 0 !important;
  padding: 0.9em 0 !important;
  text-align: left !important;
  font-family: "Space Grotesk","Helvetica Neue",Helvetica,Arial,sans-serif !important;
  font-size: 0.95em !important;
  line-height: 1.6 !important;
  color: #efe4d0 !important;
}

#outer #main.stats-index .index li a {
  color: #efe4d0 !important;
  text-decoration: none !important;
}

#outer #main.stats-index .index li a:hover,
#outer #main.stats-index .index li a:focus {
  color: #ff4a33 !important;
  text-decoration: underline !important;
  background: transparent !important;
}

#outer #main.stats-index .index h4,
#outer #main.stats-index .index h5 {
  font-family: Unbounded,"Arial Black","Helvetica Neue",Arial,sans-serif !important;
  font-weight: 700 !important;
  font-size: 1.4em !important;
  line-height: 1.2 !important;
  letter-spacing: -.01em !important;
  text-transform: none !important;
  color: #efe4d0 !important;
  background: transparent !important;
  border: none !important;
  border-bottom: 1px solid rgba(229,184,92,.3) !important;
  margin: 2em 0 0.5em !important;
  padding-bottom: 0.3em !important;
}

#outer #main.stats-index .index li > dl:not(.stats) {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: baseline !important;
  justify-content: space-between !important;
  column-gap: 2em !important;
  width: 100% !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main.stats-index .index li > dl:not(.stats) > dt {
  flex: 1 1 16em !important;
  float: none !important;
  clear: none !important;
  width: auto !important;
  min-width: 0 !important;
  margin: 0 !important;
  padding: 0 !important;
  border: none !important;
  text-align: left !important;
}

#outer #main.stats-index .index li > dl:not(.stats) > dd {
  flex: 0 1 auto !important;
  float: none !important;
  clear: none !important;
  width: auto !important;
  min-width: 0 !important;
  margin: 0 !important;
  padding: 0 !important;
  border: none !important;
  background: transparent !important;
  text-align: right !important;
}

#outer #main.stats-index dl.stats {
  display: block !important;
  float: none !important;
  clear: none !important;
  width: auto !important;
  margin: 0 !important;
  padding-left: 0 !important;
  text-align: right !important;
}

#outer #main.stats-index dl.stats dt,
#outer #main.stats-index .index dl.stats dt {
  float: none !important;
  display: inline !important;
  margin: 0 0.4em 0 1em !important;
  padding: 0 !important;
  border: none !important;
  font-family: "JetBrains Mono","SF Mono",Menlo,Consolas,"Courier New",monospace !important;
  font-size: 11px !important;
  font-weight: 400 !important;
  letter-spacing: 0.12em !important;
  text-transform: uppercase !important;
  color: #b9ad98 !important;
}

#outer #main.stats-index dl.stats dd,
#outer #main.stats-index .index dl.stats dd {
  float: none !important;
  display: inline !important;
  margin: 0 !important;
  padding: 0 !important;
  border: none !important;
  background: transparent !important;
  color: #efe4d0 !important;
  font-family: "JetBrains Mono","SF Mono",Menlo,Consolas,"Courier New",monospace !important;
  font-size: 12px !important;
  font-weight: 700 !important;
}

#outer #main.stats-index ul.statistics.index > li.fandom,
#outer #main.stats-index ul.statistics.index > li.listbox,
#outer #main ul.statistics.index > li.fandom.listbox,
#outer #main .statistics.index > li.fandom.listbox {
  box-sizing: border-box !important;
  margin: 0 0 1.4em !important;
  padding: 0.2em 1.4em 0.8em !important;
  background: #151313 !important;
  border: 1px solid rgba(229,184,92,.3) !important;
  border-top: 3px solid #ff4a33 !important;
  box-shadow: none !important;
}

#outer #main.stats-index div.wrapper > dl.statistics.meta,
#outer #main.stats-index dl.statistics.meta,
#outer #main dl.statistics.meta.group,
#outer #main.stats-index dl.statistics.meta dt,
#outer #main.stats-index dl.statistics.meta dd {
  border: none !important;
}

#outer #main.stats-index dl.statistics dt,
#outer #main.stats-index dl.statistics dd,
#outer #main.stats-index dl.statistics dt.kudos,
#outer #main.stats-index dl.statistics dd.kudos {
  border: none !important;
}

#outer #main.stats-index dl.statistics dt:after,
#outer #main.stats-index dl.statistics dd:after,
#outer #main dl.statistics.meta > dd:after {
  content: none !important;
  display: none !important;
}

#outer #main.stats-index li.fandom ul.index > li,
#outer #main.stats-index .listbox ul.index > li {
  border-bottom: none !important;
  font-size: 1.1em !important;
  padding: 0.7em 0 !important;
}

#outer #main.stats-index li.fandom ul.index > li > dl > dt a {
  font-weight: 700 !important;
}

#outer #main.stats-index li.fandom ul.index > li > dl > dt span.words {
  font-size: 0.85em !important;
}

#outer #main.stats-index li.fandom ul.index .heading,
#outer #main.stats-index li.listbox ul.index .heading {
  border: none !important;
}

#outer #main.subscriptions-index > ul.navigation.actions {
  margin-bottom: 0 !important;
  padding-bottom: 0 !important;
  border-bottom: none !important;
}

#outer #main.subscriptions-index dl.subscription.index {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: stretch !important;
  box-sizing: border-box !important;
  width: 100% !important;
  background: transparent !important;
  border: none !important;
  border-top: 3px solid rgba(229,184,92,.6) !important;
  margin: 18px 0 0 !important;
  padding: 0 !important;
}

#outer #main.subscriptions-index dl.subscription.index dt,
#outer #main.subscriptions-index dl.subscription.index dd {
  align-self: stretch !important;
  float: none !important;
  clear: none !important;
  box-sizing: border-box !important;
  width: auto !important;
  min-width: 0 !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  border-bottom: 1px solid rgba(229,184,92,.3) !important;
  margin: 0 !important;
}

#outer #main.subscriptions-index dl.subscription.index dt {
  flex: 1 1 60% !important;
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: center !important;
  column-gap: 0.4em !important;
  padding: 14px 1.5em 14px 0 !important;
  color: #efe4d0 !important;
  font-family: "Space Grotesk","Helvetica Neue",Helvetica,Arial,sans-serif !important;
  font-size: 0.95em !important;
  line-height: 1.5 !important;
  text-align: left !important;
  overflow-wrap: anywhere !important;
}

#outer #main.subscriptions-index dl.subscription.index dd {
  flex: 0 0 auto !important;
  display: flex !important;
  align-items: center !important;
  justify-content: flex-end !important;
  position: relative !important;
  padding: 14px 0 !important;
}

#outer #main.subscriptions-index dl.subscription.index dd:after {
  content: "Unsubscribe" !important;
  display: inline-block !important;
  visibility: visible !important;
  height: auto !important;
  width: auto !important;
  clear: none !important;
  overflow: visible !important;
  padding: 4px 0 !important;
  border-bottom: 2px solid transparent !important;
  color: #efe4d0 !important;
  font-family: "JetBrains Mono","SF Mono",Menlo,Consolas,"Courier New",monospace !important;
  font-weight: 700 !important;
  font-size: 11px !important;
  letter-spacing: 0.16em !important;
  line-height: 1.3 !important;
  text-transform: uppercase !important;
  white-space: nowrap !important;
}

#outer #main.subscriptions-index dl.subscription.index dd:hover:after,
#outer #main.subscriptions-index dl.subscription.index dd:focus-within:after {
  color: #ff4a33 !important;
  border-bottom-color: #ff4a33 !important;
}

#outer #main.subscriptions-index dl.subscription.index dt a {
  color: #efe4d0 !important;
  font-family: "Space Grotesk","Helvetica Neue",Helvetica,Arial,sans-serif !important;
  font-weight: 700 !important;
  font-size: 1.05em !important;
  letter-spacing: 0 !important;
  text-transform: none !important;
}

#outer #main.subscriptions-index dl.subscription.index dt a[rel="author"] {
  color: #ff4a33 !important;
  font-family: "Space Grotesk","Helvetica Neue",Helvetica,Arial,sans-serif !important;
  font-size: 0.9em !important;
  text-transform: none !important;
  letter-spacing: 0 !important;
}

#outer #main.subscriptions-index form.edit_subscription {
  position: static !important;
  display: block !important;
  width: 0 !important;
  height: 0 !important;
  overflow: visible !important;
  background: transparent !important;
  border: none !important;
  margin: 0 !important;
  padding: 0 !important;
  max-width: none !important;
}

#outer #main.subscriptions-index dl.subscription.index dd input[type="submit"] {
  position: absolute !important;
  top: 0 !important;
  right: 0 !important;
  bottom: 0 !important;
  left: 0 !important;
  width: 100% !important;
  height: 100% !important;
  max-width: none !important;
  margin: 0 !important;
  padding: 0 !important;
  opacity: 0 !important;
  cursor: pointer !important;
  background: transparent !important;
  border: 0 !important;
  font-size: 0 !important;
}

#outer #main.subscriptions-index dl.subscription.index dd input[type="submit"]:hover,
#outer #main.subscriptions-index dl.subscription.index dd input[type="submit"]:focus {
  background: transparent !important;
  border: 0 !important;
  opacity: 0 !important;
}

#outer #main.works-navigate ol.chapter.index {
  background: transparent !important;
  border: none !important;
  border-top: 1px solid rgba(229,184,92,.3) !important;
  list-style: none !important;
  margin: 1.2em 0 0 !important;
  padding: 0 !important;
}

#outer #main.works-navigate ol.chapter.index li {
  display: block !important;
  background: transparent !important;
  border: none !important;
  border-bottom: 1px solid rgba(229,184,92,.3) !important;
  margin: 0 !important;
  padding: 0.8em 0 !important;
}

#outer #main.works-navigate ol.chapter.index li a {
  color: #efe4d0 !important;
  font-family: "Space Grotesk","Helvetica Neue",Helvetica,Arial,sans-serif !important;
  font-weight: 700 !important;
  font-size: 1.05em !important;
  letter-spacing: 0 !important;
  text-transform: none !important;
}

#outer #main.works-navigate .datetime {
  margin-left: 0.8em !important;
  color: #b9ad98 !important;
  font-family: "JetBrains Mono","SF Mono",Menlo,Consolas,"Courier New",monospace !important;
  font-size: 11px !important;
  letter-spacing: 0.12em !important;
  text-transform: uppercase !important;
}

#outer #main .reading h4.viewed,
#outer #main .reading .deleted h4.viewed,
#outer #main h4.viewed {
  box-sizing: border-box !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  border-top: 1px solid rgba(229,184,92,.3) !important;
  margin: 1.2em 0 0 !important;
  padding: 0.9em 0 0 !important;
  color: #b9ad98 !important;
  font-family: "JetBrains Mono","SF Mono",Menlo,Consolas,"Courier New",monospace !important;
  font-weight: 400 !important;
  font-size: 11px !important;
  letter-spacing: 0.12em !important;
  line-height: 2.2 !important;
  text-align: left !important;
  text-transform: uppercase !important;
  overflow: hidden !important;
}

#outer #main .reading h4.viewed a,
#outer #main .reading h4.viewed .actions,
#outer #main .reading h4.viewed span.actions a,
#outer #main li.reading.blurb .actions a,
#outer #main li.reading.blurb .actions input {
  display: inline-block !important;
  vertical-align: middle !important;
  margin: 3px 0 3px 0.6em !important;
}

#outer #main .reading .user.module {
  float: none !important;
  clear: both !important;
  width: auto !important;
  background: transparent !important;
  border: none !important;
}

#outer #main .collection .header,
#outer #main .collection .wrapper,
#outer #main .collection .module,
#outer #main .user.home .module,
#outer #main .profile .module {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
}

#outer #main .splash {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: flex-start !important;
  justify-content: space-between !important;
  column-gap: 4% !important;
  background: transparent !important;
  border: none !important;
}

#outer #main .splash > .favorite,
#outer #main .splash > .module.favorite {
  order: 1 !important;
  float: none !important;
  clear: none !important;
  box-sizing: border-box !important;
  width: 48% !important;
  margin: 0 0 2em !important;
}

#outer #main .splash > .latest,
#outer #main .splash > .latest.messages,
#outer #main .splash > .messages,
#outer #main .splash > .module.messages,
#outer #main .splash > .inbox,
#outer #main .splash > .unread {
  order: 2 !important;
  float: none !important;
  clear: none !important;
  box-sizing: border-box !important;
  width: 48% !important;
  margin: 0 0 2em !important;
}

#outer #main .splash > .random,
#outer #main .splash > .random.readings,
#outer #main .splash > .readings,
#outer #main .splash > .browse,
#outer #main .splash > .module.browse {
  order: 3 !important;
  float: none !important;
  clear: both !important;
  box-sizing: border-box !important;
  width: 100% !important;
  margin: 0 !important;
}

#outer #main .splash .module,
#outer #main.home .module {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
}

#outer #main .splash .heading,
#outer #main .splash h3.heading,
#outer #main .splash h4.heading,
#outer #main .splash .title,
#outer #main .splash span.title,
#outer #main.home .heading,
#outer #main.home h3.heading,
#outer #main.home h4.heading,
#outer #main.home .title {
  font-family: Unbounded,"Arial Black","Helvetica Neue",Arial,sans-serif !important;
  font-weight: 700 !important;
  font-size: 20px !important;
  letter-spacing: -.01em !important;
  text-transform: none !important;
  color: #efe4d0 !important;
  background: transparent !important;
  border: none !important;
  border-bottom: 1px solid rgba(229,184,92,.6) !important;
  margin: 0 0 0.8em !important;
  padding: 0 0 0.5em !important;
}

#outer #main .splash .favorite li a,
#outer #main .splash li a,
#outer #main .splash .favorite a,
#outer #main .splash .favorite a.tag,
#outer #main .favorite.module a.tag,
#outer #main .favorite.module li a {
  background: transparent !important;
  color: #efe4d0 !important;
  font-family: "Space Grotesk","Helvetica Neue",Helvetica,Arial,sans-serif !important;
  font-size: 1em !important;
  line-height: 1.9 !important;
  font-weight: normal !important;
  letter-spacing: 0 !important;
  text-transform: none !important;
}

#outer #main .splash .favorite li a:hover,
#outer #main .splash li a:hover {
  color: #ff4a33 !important;
  text-decoration: underline !important;
  background: transparent !important;
}

#outer #main.home .browse p {
  font-family: "Space Grotesk","Helvetica Neue",Helvetica,Arial,sans-serif !important;
  font-size: 1em !important;
  line-height: 1.7 !important;
  color: #efe4d0 !important;
  max-width: 40em !important;
  margin: 0 0 1.6em !important;
}

#outer #main.home .browse ul {
  display: block !important;
  background: transparent !important;
  border: none !important;
  border-top: 1px solid rgba(229,184,92,.3) !important;
  margin: 0 !important;
  padding: 0 !important;
  list-style: none !important;
}

#outer #main.home .browse li {
  display: block !important;
  float: none !important;
  width: auto !important;
  background: transparent !important;
  border: none !important;
  border-bottom: 1px solid rgba(229,184,92,.3) !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main.home .browse li a {
  display: block !important;
  background: none !important;
  color: #efe4d0 !important;
  text-decoration: none !important;
  font-family: Unbounded,"Arial Black","Helvetica Neue",Arial,sans-serif !important;
  font-weight: 700 !important;
  font-size: 20px !important;
  letter-spacing: -.01em !important;
  text-transform: none !important;
  line-height: 1.3 !important;
  padding: 0.8em 0 !important;
}

#outer #main.home .browse li a:hover,
#outer #main.home .browse li a:focus {
  color: #ff4a33 !important;
  text-decoration: underline !important;
  background: transparent !important;
}

#outer #footer,
#outer #footer.region,
#footer,
#footer.region {
  position: relative !important;
  box-sizing: border-box !important;
  background: transparent !important;
  background-image: none !important;
  color: #efe4d0 !important;
  border: none !important;
  border-top: 1px solid rgba(229,184,92,.3) !important;
  margin-top: 0 !important;
  padding: 24px 0 60px !important;
  opacity: 1 !important;
}

#outer #footer:before,
#outer #footer:after {
  content: none !important;
  display: none !important;
}

#outer #footer > ul,
#outer #footer ul.navigation,
#outer #footer > ul.module {
  position: relative !important;
  display: flex !important;
  flex-wrap: wrap !important;
  box-sizing: border-box !important;
  width: 100% !important;
  max-width: none !important;
  margin: 0 !important;
  padding: 0 !important;
  border: none !important;
  background: transparent !important;
  list-style: none !important;
}

#outer #footer li.module,
#outer #footer ul.navigation > li {
  box-sizing: border-box !important;
  flex: 1 1 180px !important;
  float: none !important;
  width: auto !important;
  min-width: 0 !important;
  background: transparent !important;
  border: none !important;
  margin: 0 28px 20px 0 !important;
  padding: 0 !important;
}

#outer #footer .heading,
#outer #footer h3.heading,
#outer #footer h4.heading,
#footer .heading,
#footer h4.heading {
  background: transparent !important;
  color: #efe4d0 !important;
  font-family: "JetBrains Mono","SF Mono",Menlo,Consolas,"Courier New",monospace !important;
  font-weight: 700 !important;
  font-size: 11px !important;
  letter-spacing: 0.14em !important;
  text-transform: uppercase !important;
  margin: 0 0 8px !important;
  padding: 0 !important;
  border: none !important;
}

#outer #footer ul.menu {
  display: block !important;
  background: transparent !important;
  border: none !important;
  margin: 0 !important;
  padding: 0 !important;
  list-style: none !important;
}

#outer #footer li,
#outer #footer ul.menu li,
#footer li {
  display: block !important;
  float: none !important;
  background: transparent !important;
  border: none !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #footer a,
#outer #footer a:link,
#outer #footer a:visited,
#outer #footer .menu a,
#footer a,
#footer .menu a {
  display: inline-block !important;
  background: none !important;
  background-image: none !important;
  border: none !important;
  margin: 0 !important;
  padding: 2px 0 !important;
  color: #b9ad98 !important;
  font-family: "JetBrains Mono","SF Mono",Menlo,Consolas,"Courier New",monospace !important;
  font-size: 11px !important;
  font-weight: 400 !important;
  letter-spacing: 0.1em !important;
  line-height: 1.7 !important;
  text-transform: uppercase !important;
  text-decoration: none !important;
}

#outer #footer a:hover,
#outer #footer a:focus,
#footer a:hover {
  background: transparent !important;
  color: #ff4a33 !important;
  text-decoration: none !important;
}

#outer #footer .menu li form.button_to,
#outer #footer ul li form.button_to,
#outer #footer form {
  display: inline !important;
  background: none !important;
  border: none !important;
  margin: 0 !important;
  padding: 0 !important;
  max-width: none !important;
}

#outer #footer .menu li button,
#outer #footer ul li form.button_to button,
#outer #footer button,
#footer .menu li button {
  appearance: none !important;
  -webkit-appearance: none !important;
  display: inline !important;
  background: none !important;
  background-image: none !important;
  border: none !important;
  margin: 0 !important;
  padding: 2px 0 !important;
  color: #b9ad98 !important;
  font-family: "JetBrains Mono","SF Mono",Menlo,Consolas,"Courier New",monospace !important;
  font-size: 11px !important;
  font-weight: 400 !important;
  letter-spacing: 0.1em !important;
  line-height: 1.7 !important;
  text-transform: uppercase !important;
  text-decoration: none !important;
  cursor: pointer !important;
}

#outer #footer .menu li button:hover,
#footer .menu li button:hover {
  color: #ff4a33 !important;
}

#outer #footer select {
  background: #0c0b0b !important;
  border: 1px solid rgba(229,184,92,.6) !important;
  color: #b9ad98 !important;
  font-family: "JetBrains Mono","SF Mono",Menlo,Consolas,"Courier New",monospace !important;
  font-size: 11px !important;
  letter-spacing: 0.1em !important;
  text-transform: uppercase !important;
  padding: 5px 8px !important;
  margin: 4px 4px 0 0 !important;
}

#outer #footer input[type="submit"] {
  background: #e2331f !important;
  border: 1px solid #e2331f !important;
  color: #e5b85c !important;
  font-family: "JetBrains Mono","SF Mono",Menlo,Consolas,"Courier New",monospace !important;
  font-weight: 700 !important;
  font-size: 11px !important;
  letter-spacing: 0.16em !important;
  text-transform: uppercase !important;
  padding: 6px 12px !important;
  cursor: pointer !important;
}

#outer #footer input[type="submit"]:hover {
  background: #ff4a33 !important;
  border-color: #ff4a33 !important;
  color: #0c0b0b !important;
}

#outer {
  max-width: 1200px !important;
  margin: 0 auto !important;
  padding: 0 24px !important;
  box-sizing: border-box !important;
  background-image: none !important;
}

#outer #inner,
#inner {
  display: flow-root !important;
  max-width: none !important;
  margin: 0 !important;
  padding: 0 0 40px !important;
}

#outer .hidden.hidden:not(.narrow-shown):not([style*="display"]),
#outer #main .hidden.hidden:not(.narrow-shown):not([style*="display"]),
#outer #header .hidden.hidden:not(.narrow-shown):not([style*="display"]),
#outer #dashboard .hidden.hidden:not(.narrow-shown):not([style*="display"]),
#outer #footer .hidden.hidden:not(.narrow-shown):not([style*="display"]),
#outer #main .actions .hidden.hidden:not(.narrow-shown):not([style*="display"]),
#outer #main ul.actions li.hidden.hidden:not(.narrow-shown):not([style*="display"]),
#outer #main .navigation.actions .expandable.hidden.hidden:not(.narrow-shown):not([style*="display"]),
#outer #main ul.expandable.secondary.hidden.hidden:not(.narrow-shown):not([style*="display"]),
#outer #main #chapter_index.hidden.hidden:not(.narrow-shown):not([style*="display"]),
#outer #main .hideme.hideme,
#outer #main a[style*="display: none"],
#outer #main a[style*="display:none"],
#outer #main li[style*="display: none"],
#outer #main li[style*="display:none"],
#outer #main ul[style*="display: none"],
#outer #main ul[style*="display:none"],
#outer #main div[style*="display: none"],
#outer #main div[style*="display:none"],
#outer #main p[style*="display: none"],
#outer #main p[style*="display:none"],
#outer #main form[style*="display: none"],
#outer #main form[style*="display:none"],
#outer #main .actions a[style*="display: none"],
#outer #main .actions li[style*="display: none"],
#outer #main ul.actions li[style*="display: none"],
#outer #main ul.navigation.actions li[style*="display: none"],
#outer #header .menu[style*="display: none"],
#outer #header .menu[style*="display:none"],
#outer #header ul.menu[style*="display: none"],
#outer #header ul.menu[style*="display:none"],
#outer #main ul.expandable.secondary[style*="display: none"],
#outer #main ul.expandable.secondary[style*="display:none"],
#outer #main ul.expandable[style*="display: none"],
#outer #main ul.expandable[style*="display:none"],
#outer #main div.expandable[style*="display: none"],
#outer #main div.expandable[style*="display:none"],
#outer #main ul.menu[style*="display: none"],
#outer #main ul.menu[style*="display:none"],
#outer #main li.download ul[style*="display: none"],
#outer #main li.download ul[style*="display:none"],
#outer #main li.chapter ul[style*="display: none"],
#outer #main li.chapter ul[style*="display:none"],
#outer #main #chapter_index[style*="display: none"],
#outer #main #chapter_index[style*="display:none"],
#outer #main .dynamic[style*="display: none"],
#outer #main .dynamic[style*="display:none"],
#outer #main .toggled[style*="display: none"],
#outer #main .toggled[style*="display:none"] {
  display: none !important;
}

html,
body {
  background: #0c0b0b !important;
}

#outer {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: flex-start !important;
  max-width: 1280px !important;
  min-height: 100% !important;
  margin: 0 auto !important;
  padding: 0 !important;
  background-image: repeating-linear-gradient(45deg, rgba(229,184,92,.75) 0 1px, transparent 1px 8.0139px), repeating-linear-gradient(-45deg, rgba(229,184,92,.75) 0 1px, transparent 1px 8.0139px), linear-gradient(90deg, #e2331f 0 176px, #0c0b0b 176px) !important;
  background-position: 176px 0, 176px 0, 0 0 !important;
  background-size: 14px 68px, 14px 68px, 100% 68px !important;
  background-repeat: repeat-y, repeat-y, repeat-y !important;
  background-color: transparent !important;
}

#outer #header,
#outer #header.region {
  display: flex !important;
  flex-direction: column !important;
  flex: 0 0 176px !important;
  order: 0 !important;
  box-sizing: border-box !important;
  width: 176px !important;
  min-height: 720px !important;
  position: sticky !important;
  top: 0 !important;
  align-self: flex-start !important;
  padding: 28px 18px 24px !important;
  margin: 0 !important;
  border: none !important;
  background: #e2331f !important;
  z-index: 50 !important;
}

#outer #header h1.heading,
#outer #header #greeting,
#outer #header #login,
#outer #header nav,
#outer #header ul.primary,
#outer #header h2.collections {
  position: relative !important;
  float: none !important;
  clear: none !important;
  width: auto !important;
  max-width: none !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #header h1.heading {
  order: 1 !important;
  z-index: 1 !important;
}

#outer #header h1.heading a {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: flex-start !important;
  text-decoration: none !important;
  color: #efe4d0 !important;
}

#outer #header h1.heading a:before {
  content: "档\A案" !important;
  white-space: pre !important;
  display: block !important;
  font-family: "Noto Serif SC","Songti SC","STSong","SimSun","Noto Serif CJK SC","Source Han Serif SC",serif !important;
  font-weight: 900 !important;
  font-size: 60px !important;
  line-height: 1 !important;
  color: #efe4d0 !important;
  margin-right: 10px !important;
}

#outer #header h1.heading a span {
  display: block !important;
  writing-mode: vertical-rl !important;
  padding-top: 4px !important;
  font-family: Unbounded,"Arial Black","Helvetica Neue",Arial,sans-serif !important;
  font-weight: 400 !important;
  font-size: 9px !important;
  line-height: 1 !important;
  letter-spacing: .32em !important;
  text-transform: uppercase !important;
  color: #e5b85c !important;
}

#outer #header h1.heading a:after {
  content: none !important;
  display: none !important;
}

#outer #header h1.heading a:hover:before {
  color: #e5b85c !important;
}

#outer #header nav,
#outer #header ul.primary {
  order: 3 !important;
  z-index: 20 !important;
}

#outer #header ul.primary {
  display: block !important;
  margin: 22px 0 0 !important;
  border: none !important;
  border-top: 1px solid rgba(0,0,0,.28) !important;
}

#outer #header ul.primary > li {
  display: block !important;
  float: none !important;
  clear: none !important;
  background: transparent !important;
  border: none !important;
  border-bottom: 1px solid rgba(0,0,0,.28) !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #header ul.primary > li + li:before {
  content: none !important;
}

#outer #header ul.primary > li.dropdown > a,
#outer #header .primary > li.dropdown > a {
  display: block !important;
  background: none !important;
  border: none !important;
  padding: 13px 0 !important;
  margin: 0 !important;
  font-family: Unbounded,"Arial Black","Helvetica Neue",Arial,sans-serif !important;
  font-weight: 700 !important;
  font-size: 10.5px !important;
  letter-spacing: .2em !important;
  line-height: 1.3 !important;
  text-transform: uppercase !important;
  color: #e5b85c !important;
  text-decoration: none !important;
}

#outer #header ul.primary > li.dropdown > a:hover,
#outer #header ul.primary > li.dropdown > a:focus,
#outer #header .primary .dropdown:hover > a,
#outer #header .primary .open > a {
  background: rgba(0,0,0,.18) !important;
  color: #efe4d0 !important;
  text-decoration: none !important;
}

#outer #header ul.primary > li.dropdown > .menu,
#outer #header ul.user > li.dropdown > .menu,
#outer #header #greeting li.dropdown > .menu,
#outer #header #small_login,
#outer #small_login {
  top: 0 !important;
  left: 100% !important;
  right: auto !important;
  margin: 0 !important;
  width: auto !important;
  min-width: 16em !important;
  max-width: 28em !important;
}

#outer #header li.search,
#outer #header ul.primary > li.search {
  margin: 18px 0 0 !important;
  padding: 0 !important;
  border: none !important;
}

#outer #header li.search form,
#outer #header li.search fieldset,
#outer #header li.search p,
#outer #header .search .submit,
#outer #header .search span.submit,
#outer #header .search span.submit.actions,
#outer #header .search span.actions,
#outer #header #search .submit {
  display: block !important;
  margin: 0 !important;
  padding: 0 !important;
  float: none !important;
  width: auto !important;
}

#outer #header .search input,
#outer #header #site_search,
#outer #header .search input[type="text"],
#outer #header .search input[type="search"],
#outer #header input#site_search,
#outer #header .search input.text {
  display: block !important;
  box-sizing: border-box !important;
  width: 100% !important;
  height: auto !important;
  background: #0c0b0b !important;
  background-image: none !important;
  border: 1px solid #e5b85c !important;
  color: #e5b85c !important;
  font-family: "JetBrains Mono","SF Mono",Menlo,Consolas,"Courier New",monospace !important;
  font-size: 11px !important;
  line-height: 1.3 !important;
  letter-spacing: .08em !important;
  text-transform: none !important;
  padding: 8px 9px !important;
  margin: 0 0 6px !important;
}

#outer #header .search input[type="text"]:focus,
#outer #header #site_search:focus,
#outer #header input#site_search:focus {
  background: #0c0b0b !important;
  border: 1px solid #efe4d0 !important;
  outline: none !important;
}

#outer #header .search input[type="submit"],
#outer #header #site_search input[type="submit"],
#outer #header .search input[type="button"],
#outer #header .search .button,
#outer #header input.button[type="submit"] {
  appearance: none !important;
  -webkit-appearance: none !important;
  display: block !important;
  box-sizing: border-box !important;
  width: 100% !important;
  height: auto !important;
  background: #e5b85c !important;
  background-image: none !important;
  border: none !important;
  color: #0c0b0b !important;
  font-family: Unbounded,"Arial Black","Helvetica Neue",Arial,sans-serif !important;
  font-weight: 700 !important;
  font-size: 10px !important;
  line-height: 1.3 !important;
  letter-spacing: .24em !important;
  text-transform: uppercase !important;
  padding: 9px !important;
  margin: 0 !important;
  position: static !important;
  cursor: pointer !important;
}

#outer #header .search input[type="submit"]:hover,
#outer #header .search .button:hover,
#outer #header input.button[type="submit"]:hover {
  background: #efe4d0 !important;
  color: #0c0b0b !important;
}

#outer #header #greeting,
#outer #header #login {
  order: 2 !important;
  margin: 22px 0 0 !important;
  padding: 14px 0 0 !important;
  border-top: 1px solid rgba(0,0,0,.28) !important;
  z-index: 30 !important;
}

#outer #header #greeting ul.user,
#outer #header #login ul.user,
#outer #header ul.user {
  display: block !important;
  float: none !important;
  margin: 0 !important;
  padding: 0 !important;
  opacity: 1 !important;
}

#outer #header #login p.user,
#outer #header #login p.user.actions {
  display: block !important;
  float: none !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #header ul.user > li {
  display: block !important;
  float: none !important;
  clear: none !important;
  background: transparent !important;
  border: none !important;
  margin: 0 0 10px !important;
  padding: 0 !important;
}

#outer #header ul.user > li:last-child {
  margin-bottom: 0 !important;
}

#outer #header ul.user > li + li:before {
  content: none !important;
}

#outer #header ul.user > li > a,
#outer #header .user a,
#outer #header #greeting a,
#outer #header #login a,
#outer #header ul.user > li form.button_to button,
#outer #header ul.user > li button {
  display: block !important;
  background: transparent !important;
  border: none !important;
  color: #efe4d0 !important;
  font-family: Unbounded,"Arial Black","Helvetica Neue",Arial,sans-serif !important;
  font-weight: 700 !important;
  font-size: 10.5px !important;
  letter-spacing: .16em !important;
  line-height: 1.4 !important;
  text-transform: uppercase !important;
  text-decoration: none !important;
  padding: 0 !important;
  cursor: pointer !important;
  text-align: left !important;
}

#outer #header ul.user > li > a:hover,
#outer #header #greeting a:hover,
#outer #header #login a:hover,
#outer #header .user .dropdown:hover > a,
#outer #header ul.user > li button:hover {
  color: #e5b85c !important;
  background: transparent !important;
}

#outer #header #greeting .menu a,
#outer #header #greeting ul.menu a,
#outer #header #login .menu a,
#outer #header #login ul.menu a {
  display: block !important;
  padding: 0.6em 1.1em !important;
  color: #efe4d0 !important;
}

#outer #header #greeting ul.user > li > a,
#outer #header #login ul.user > li > a,
#outer #header #login p.user > a {
  text-align: center !important;

  padding: 0 0 0 .16em !important;

  overflow-wrap: anywhere !important;
}

#outer #header h2.collections,
#outer #header .collections.heading {
  order: 4 !important;
  display: block !important;
  margin: 18px 0 0 !important;
  padding: 14px 0 0 !important;
  border-top: 1px solid rgba(0,0,0,.28) !important;
  background: transparent !important;
  color: #efe4d0 !important;
  font-family: Unbounded,"Arial Black","Helvetica Neue",Arial,sans-serif !important;
  font-weight: 700 !important;
  font-size: 13px !important;
  letter-spacing: .04em !important;
  line-height: 1.3 !important;
  text-transform: none !important;
  text-align: left !important;
  overflow-wrap: anywhere !important;
}

#outer #header h2.collections a {
  color: #e5b85c !important;
}

#outer #header .donate,
#outer #header .banner,
#outer #admin-banner,
#outer .admin-banner {
  order: 5 !important;
  margin: 18px 0 0 !important;
  padding: 10px 12px !important;
  background: rgba(0,0,0,.25) !important;
  border: none !important;
  border-left: 3px solid #e5b85c !important;
  color: #efe4d0 !important;
  font-size: 11px !important;
}

#outer #header .menu,
#outer #header ul.menu,
#outer #header .dropdown .menu,
#outer #header #user_nav .menu,
#outer #header #small_login,
#outer #small_login,
#outer #main .navigation.actions .expandable,
#outer #main .navigation.actions .secondary,
#outer #main ul.actions .expandable,
#outer #main ul.actions .secondary,
#outer #main .actions ul.expandable,
#outer #main .actions div.expandable,
#outer #main ul.expandable.secondary,
#outer #main li.download ul,
#outer #main li.chapter ul,
#outer #main li.share .expandable,
#outer #main .dropdown ul.menu,
#outer #main ul.menu,
#outer #main .download ul,
#outer #main #chapter_index {
  background: #151313 !important;
  border: 1px solid #e5b85c !important;
}

#outer #inner,
#inner {
  flex: 1 1 0px !important;
  order: 1 !important;
  min-width: 0 !important;
  max-width: none !important;
  margin: 0 !important;
  padding: 36px 44px 40px 30px !important;
}

#outer #main,
#outer #main.region,
#outer #inner > #main {
  padding: 0 0 40px !important;
}

#outer #dashboard,
#outer #dashboard.own,
#outer #dashboard.region.own,
#outer #dashboard.module,
#dashboard,
#dashboard.own {

  margin: 6px 24px 0 0 !important;
  padding: 0 !important;
  border-top: 6px solid #e2331f !important;
}

#outer #dashboard a,
#outer #dashboard li a,
#outer #dashboard .actions a {
  font-family: Unbounded,"Arial Black","Helvetica Neue",Arial,sans-serif !important;
  font-weight: 700 !important;
  font-size: 10.5px !important;
  letter-spacing: .16em !important;
  text-transform: uppercase !important;
  padding: 8px 0 !important;
  border-bottom: 1px solid rgba(229,184,92,.3) !important;
}

#outer #dashboard a:hover,
#outer #dashboard a:focus,
#outer #dashboard .actions a:hover {
  color: #e5b85c !important;
}

#outer #dashboard .current,
#outer #dashboard span.current,
#outer #dashboard li.current,
#outer #dashboard .actions .current,
#outer #dashboard ul.navigation.actions > li.current,
#outer #dashboard ul.navigation > li.current,
#outer #dashboard ul.actions > li.current {
  color: #ff4a33 !important;
  font-family: Unbounded,"Arial Black","Helvetica Neue",Arial,sans-serif !important;
  font-weight: 700 !important;
  font-size: 10.5px !important;
  letter-spacing: .16em !important;
  text-transform: uppercase !important;
  padding: 8px 0 !important;
  border-bottom: 1px solid rgba(229,184,92,.3) !important;
}

#outer #dashboard .heading,
#outer #dashboard h3.heading,
#outer #dashboard h4.heading,
#outer #dashboard h5.heading {
  color: #e5b85c !important;
}

#outer #dashboard > ul + ul:before,
#outer #dashboard > ul + h4 + ul:before,
#outer #dashboard > ul.navigation + h4.landmark + ul.navigation:before {
  border-top: 1px solid #e5b85c !important;
}

#outer #main > h2.heading:not(.landmark),
#outer #main > .wrapper > h2.heading:not(.landmark) {
  margin: 0 0 26px !important;
  padding: 0 0 26px !important;
  border-bottom: 6px solid #e2331f !important;
  font-size: 46px !important;
  line-height: 1.02 !important;
  letter-spacing: -.02em !important;
  text-transform: uppercase !important;
  color: #efe4d0 !important;
  max-width: none !important;
  padding-right: 200px !important;
}

#outer #main > h2.heading:not(.landmark):after {
  content: "作品" !important;
  display: block !important;
  position: absolute !important;
  top: -54px !important;
  right: -10px !important;
  font-family: "Noto Serif SC","Songti SC","STSong","SimSun","Noto Serif CJK SC","Source Han Serif SC",serif !important;
  font-weight: 900 !important;
  font-size: 200px !important;
  line-height: 1 !important;
  letter-spacing: .04em !important;
  color: #e5b85c !important;
  opacity: .09 !important;
  text-transform: none !important;
}

#outer #main h2.heading a:hover {
  color: #ff4a33 !important;
}

#outer #main > h3.heading,
#outer #main > .wrapper > h3.heading,
#outer #main > h4.heading,
#outer #main .dashboard h3.heading {
  font-size: 26px !important;
  text-transform: uppercase !important;
  letter-spacing: .02em !important;
  color: #efe4d0 !important;
  border-bottom: 3px solid #e2331f !important;
}

#outer #main h5.heading:not(.landmark):not(.fandoms):not(.byline),
#outer #main h6.heading:not(.landmark) {
  color: #e5b85c !important;
}

#outer #main li.blurb,
#outer #main .index li.blurb,
#outer #main ol.index > li.blurb,
#outer #main ul.index > li.blurb,
#outer #main li.blurb:nth-of-type(odd),
#outer #main li.blurb:nth-of-type(even),
#outer #main ul.series.index li.blurb,
#outer #main li.series.blurb,
#outer #main.filtered .filters,
#outer #main .filters,
#outer #main #work-filters,
#outer #main #bookmark-filters,
#outer #main form.filters,
#outer #main .listbox,
#outer #main li.listbox,
#outer #main .listbox.group,
#outer #main .post.comment,
#outer #main div.post.comment,
#outer #main #add_comment_placeholder .post.comment,
#outer #main #workskin {
  position: relative !important;
  z-index: 0 !important;
  border: none !important;
  box-shadow: none !important;
  background-image: linear-gradient(135deg, transparent 15px, #e5b85c 0), linear-gradient(315deg, transparent 15px, #e5b85c 0), linear-gradient(#e5b85c, #e5b85c), linear-gradient(#e5b85c, #e5b85c) !important;
  background-position: top left, bottom right, top right, bottom left !important;
  background-size: 51% 51%, 51% 51%, 50% 50%, 50% 50% !important;
  background-repeat: no-repeat, no-repeat, no-repeat, no-repeat !important;
  background-color: transparent !important;
}

#outer #main li.blurb:before,
#outer #main .filters:before,
#outer #main #work-filters:before,
#outer #main #bookmark-filters:before,
#outer #main .listbox:before,
#outer #main .post.comment:before,
#outer #main #workskin:before {
  content: "" !important;
  display: block !important;
  position: absolute !important;
  top: 1px !important;
  left: 1px !important;
  right: 1px !important;
  bottom: 1px !important;
  z-index: -1 !important;
  width: auto !important;
  height: auto !important;
  margin: 0 !important;
  padding: 0 !important;
  clip: auto !important;
  opacity: 1 !important;
  background-image: linear-gradient(135deg, transparent 14px, #151313 0), linear-gradient(315deg, transparent 14px, #151313 0), linear-gradient(#151313, #151313), linear-gradient(#151313, #151313) !important;
  background-position: top left, bottom right, top right, bottom left !important;
  background-size: 51% 51%, 51% 51%, 50% 50%, 50% 50% !important;
  background-repeat: no-repeat, no-repeat, no-repeat, no-repeat !important;
  background-color: transparent !important;
}

#outer #main li.blurb,
#outer #main .index li.blurb,
#outer #main ol.index > li.blurb,
#outer #main ul.index > li.blurb,
#outer #main ul.series.index li.blurb,
#outer #main li.series.blurb {
  padding: 22px 24px 20px !important;
  margin: 0 0 18px !important;
  min-height: 0 !important;
}

#outer #main li.picture.blurb,
#outer #main ol.index > li.picture.blurb,
#outer #main ul.index > li.picture.blurb,
#outer #main li.user.blurb,
#outer #main ol.index > li.user.blurb,
#outer #main ul.index > li.user.blurb,
#outer #main li.pseud.blurb,
#outer #main ol.index > li.pseud.blurb,
#outer #main ul.index > li.pseud.blurb,
#outer #main li.collection.blurb,
#outer #main ol.index > li.collection.blurb,
#outer #main ul.index > li.collection.blurb,
#outer #main li.skin.blurb,
#outer #main ol.index > li.skin.blurb,
#outer #main ul.index > li.skin.blurb {
  padding-left: 130px !important;
}

#outer #main li.picture.blurb > dl.stats,
#outer #main .index li.picture.blurb > dl.stats,
#outer #main .index li.user.blurb > dl.stats,
#outer #main .index li.pseud.blurb > dl.stats,
#outer #main .index li.collection.blurb > dl.stats,
#outer #main .index li.skin.blurb > dl.stats {
  margin-left: -130px !important;
}

#outer #main li.picture.blurb > ul.actions,
#outer #main li.picture.blurb > p.actions,
#outer #main li.picture.blurb > .user,
#outer #main li.user.blurb > ul.actions,
#outer #main li.pseud.blurb > ul.actions,
#outer #main li.collection.blurb > ul.actions,
#outer #main li.skin.blurb > ul.actions {
  margin-left: -106px !important;
}

#outer #main li.blurb.draft,
#outer #main li.draft {
  background-image: linear-gradient(135deg, transparent 15px, #e2331f 0), linear-gradient(315deg, transparent 15px, #e2331f 0), linear-gradient(#e2331f, #e2331f), linear-gradient(#e2331f, #e2331f) !important;
  background-position: top left, bottom right, top right, bottom left !important;
  background-size: 51% 51%, 51% 51%, 50% 50%, 50% 50% !important;
  background-repeat: no-repeat, no-repeat, no-repeat, no-repeat !important;
  background-color: transparent !important;
}

#outer #main li.blurb ul.required-tags,
#outer #main .blurb ul.required-tags,
#outer #main li.blurb .header ul.required-tags {
  display: flex !important;
  flex-direction: row !important;
  flex-wrap: wrap !important;
  align-items: flex-start !important;
  align-content: flex-start !important;
  position: static !important;
  order: 3 !important;
  flex: 1 1 121px !important;
  box-sizing: border-box !important;
  width: auto !important;
  min-width: 0 !important;
  max-width: none !important;

  height: auto !important;
  min-height: 0 !important;
  max-height: 116px !important;
  aspect-ratio: 2.4 !important;
  margin: 0 0 -12px !important;
  padding: 0 14px 0 0 !important;
  overflow: visible !important;
}

#outer #main .blurb ul.required-tags li {
  flex: 1 1 34% !important;
  min-width: 99px !important;
  box-sizing: border-box !important;
  margin: 0 8px 6px 0 !important;
}

#outer #main .blurb .required-tags .rating,
#outer #main .blurb .required-tags .warnings,
#outer #main .blurb .required-tags .category,
#outer #main .blurb .required-tags .iswip,
#outer #main .blurb .required-tags .external-work {
  display: flex !important;
  flex-direction: row !important;
  align-items: center !important;
  box-sizing: border-box !important;
  width: auto !important;
  height: auto !important;
  margin: 0 !important;
  padding: 0 !important;
  border: none !important;
  background: none !important;
  font-size: 0 !important;
  line-height: 1 !important;
  text-align: left !important;
  white-space: normal !important;
}

#outer #main .blurb .required-tags .rating:before,
#outer #main .blurb .required-tags .warnings:before,
#outer #main .blurb .required-tags .category:before,
#outer #main .blurb .required-tags .iswip:before,
#outer #main .blurb .required-tags .external-work:before {
  display: flex !important;
  align-items: center !important;
  justify-content: center !important;
  flex: 0 0 40px !important;
  box-sizing: border-box !important;
  width: 40px !important;
  height: 40px !important;
  margin: 0 !important;
  padding: 0 0 1px !important;
  border: 1px solid rgba(229,184,92,.7) !important;
  background: #1c1616 !important;
  box-shadow: inset 0 0 0 3px #1c1616, inset 0 0 0 4px rgba(229,184,92,.3) !important;
  color: #efe4d0 !important;
  font-family: "Noto Serif SC","Songti SC","STSong","SimSun","Noto Serif CJK SC","Source Han Serif SC",serif !important;
  font-style: normal !important;
  font-weight: 900 !important;
  font-size: 23px !important;
  line-height: 1 !important;
  letter-spacing: 0 !important;
  text-transform: none !important;
  white-space: nowrap !important;
}

#outer #main .blurb .required-tags .rating:after,
#outer #main .blurb .required-tags .warnings:after,
#outer #main .blurb .required-tags .category:after,
#outer #main .blurb .required-tags .iswip:after,
#outer #main .blurb .required-tags .external-work:after {
  display: block !important;
  flex: 1 1 auto !important;
  box-sizing: border-box !important;
  width: auto !important;
  min-width: 0 !important;
  margin: 0 0 0 7px !important;
  padding: 0 !important;
  border: none !important;
  background: none !important;
  color: #9a7a3c !important;
  font-family: "JetBrains Mono","SF Mono",Menlo,Consolas,"Courier New",monospace !important;
  font-style: normal !important;
  font-weight: 700 !important;
  font-size: 8px !important;
  line-height: 1.3 !important;
  letter-spacing: .06em !important;
  text-transform: uppercase !important;
  text-align: left !important;
  white-space: normal !important;
}

#outer #main .blurb .required-tags .rating-general-audience:before {
  border-color: #4a9a77 !important;
  background: #2e6b52 !important;
  box-shadow: inset 0 0 0 3px #2e6b52, inset 0 0 0 4px rgba(243,230,200,.35) !important;
  color: #f3e6c8 !important;
}

#outer #main .blurb .required-tags .rating-teen:before {
  border-color: #dcae4e !important;
  background: #b8862b !important;
  box-shadow: inset 0 0 0 3px #b8862b, inset 0 0 0 4px rgba(26,16,16,.3) !important;
  color: #1a1010 !important;
}

#outer #main .blurb .required-tags .rating-mature:before {
  border-color: #ee7a3a !important;
  background: #cf561b !important;
  box-shadow: inset 0 0 0 3px #cf561b, inset 0 0 0 4px rgba(255,236,210,.35) !important;
  color: #fff1dc !important;
}

#outer #main .blurb .required-tags .rating-explicit:before {
  border-color: #ff4a33 !important;
  background: #c8221a !important;
  box-shadow: inset 0 0 0 3px #c8221a, inset 0 0 0 4px rgba(246,223,168,.5) !important;
  color: #f6dfa8 !important;
}

#outer #main .blurb .required-tags .rating-notrated:before,
#outer #main .blurb .required-tags .rating-none:before,
#outer #main .blurb .required-tags .warning-no:before {
  border-color: rgba(229,184,92,.42) !important;
  color: #b9ad98 !important;
}

#outer #main .blurb .required-tags .warning-yes:before {
  border-color: #ff4a33 !important;
  box-shadow: inset 0 0 0 3px #1c1616, inset 0 0 0 4px rgba(255,74,51,.4) !important;
  color: #ff4a33 !important;
}

#outer #main .blurb .required-tags .warning-yes:after {
  color: #ff4a33 !important;
}

#outer #main .blurb .required-tags .warning-choosenotto:before {
  border-color: #f0a040 !important;
  box-shadow: inset 0 0 0 3px #1c1616, inset 0 0 0 4px rgba(240,160,64,.4) !important;
  color: #f0a040 !important;
}

#outer #main .blurb .required-tags .warning-choosenotto:after {
  color: #d9923f !important;
}

#outer #main .blurb .required-tags .iswip:before,
#outer #main .blurb .required-tags .external-work:before {
  border-radius: 50% !important;
}

#outer #main .blurb .required-tags .complete-yes:before {
  border-color: #f3cf7f !important;
  background: #e5b85c !important;
  box-shadow: inset 0 0 0 3px #e5b85c, inset 0 0 0 4px rgba(26,16,16,.3) !important;
  color: #1a1010 !important;
}

#outer #main .blurb .required-tags .complete-no:before {
  border: 1px dashed #e5b85c !important;
  box-shadow: none !important;
  color: #e5b85c !important;
}

#outer #main .blurb .required-tags .external-work:before {
  border: 1px dotted rgba(239,228,208,.7) !important;
  box-shadow: none !important;
  color: #d8ccb6 !important;
}

#outer #main .blurb .required-tags li a:hover span:after,
#outer #main .blurb .required-tags li a:focus span:after {
  color: #ff4a33 !important;
}

#outer #main li.work.blurb,
#outer #main ol.index > li.work.blurb,
#outer #main ul.index > li.work.blurb,
#outer #main ul.series.index li.work.blurb,
#outer #main li.bookmark.blurb,
#outer #main ol.index > li.bookmark.blurb,
#outer #main ul.index > li.bookmark.blurb,
#outer #main ul.series.index li.bookmark.blurb,
#outer #main li.series.blurb,
#outer #main ol.index > li.series.blurb,
#outer #main ul.index > li.series.blurb,
#outer #main ul.series.index li.series.blurb,
#outer #main li.external-work.blurb,
#outer #main ol.index > li.external-work.blurb,
#outer #main ul.index > li.external-work.blurb,
#outer #main ul.series.index li.external-work.blurb,
#outer #main li.external_work.blurb,
#outer #main ol.index > li.external_work.blurb,
#outer #main ul.index > li.external_work.blurb,
#outer #main ul.series.index li.external_work.blurb {
  display: flex;
  flex-direction: row !important;
  flex-wrap: wrap !important;
  align-items: flex-start !important;
  align-content: flex-start !important;
}

#outer #main li.work.blurb > *,
#outer #main li.bookmark.blurb > *,
#outer #main li.series.blurb > *,
#outer #main li.external-work.blurb > *,
#outer #main li.external_work.blurb > * {
  flex: 1 1 100% !important;
  min-width: 0 !important;
}

#outer #main li.work.blurb > h6.landmark,
#outer #main li.bookmark.blurb > h6.landmark,
#outer #main li.series.blurb > h6.landmark,
#outer #main li.external-work.blurb > h6.landmark,
#outer #main li.external_work.blurb > h6.landmark {
  display: block !important;
  position: static !important;
  top: auto !important;
  left: auto !important;
  flex: 0 0 16% !important;
  width: auto !important;
  min-width: 121px !important;
  height: 0 !important;
  min-height: 0 !important;
  margin: 0 !important;
  padding: 0 !important;
  overflow: hidden !important;
  clip: auto !important;
  border: none !important;
  background: none !important;
  color: transparent !important;
}

#outer #main li.work.blurb > ul.tags,
#outer #main li.bookmark.blurb > ul.tags,
#outer #main li.series.blurb > ul.tags,
#outer #main li.external-work.blurb > ul.tags,
#outer #main li.external_work.blurb > ul.tags,
#outer #main li.work.blurb > blockquote.summary,
#outer #main li.bookmark.blurb > blockquote.summary,
#outer #main li.series.blurb > blockquote.summary,
#outer #main li.external-work.blurb > blockquote.summary,
#outer #main li.external_work.blurb > blockquote.summary,
#outer #main li.work.blurb > ul.series,
#outer #main li.bookmark.blurb > ul.series,
#outer #main li.series.blurb > ul.series,
#outer #main li.external-work.blurb > ul.series,
#outer #main li.external_work.blurb > ul.series {
  flex: 1 1 70% !important;
  min-width: 270px !important;
}

#outer #main li.work.blurb > p.caution.notice,
#outer #main li.bookmark.blurb > p.caution.notice,
#outer #main li.series.blurb > p.caution.notice,
#outer #main li.external-work.blurb > p.caution.notice,
#outer #main li.external_work.blurb > p.caution.notice {
  order: -1 !important;
}

#outer #main li.work.blurb:after,
#outer #main li.bookmark.blurb:after,
#outer #main li.series.blurb:after,
#outer #main li.external-work.blurb:after,
#outer #main li.external_work.blurb:after {
  order: 99 !important;
  flex: 0 0 100% !important;
}

#outer #main li.work.blurb:not(:has(blockquote.summary)):not(:has(ul.series)) > ul.tags,
#outer #main li.bookmark.blurb:not(:has(blockquote.summary)):not(:has(ul.series)) > ul.tags,
#outer #main li.series.blurb:not(:has(blockquote.summary)):not(:has(ul.series)) > ul.tags,
#outer #main li.external-work.blurb:not(:has(blockquote.summary)):not(:has(ul.series)) > ul.tags,
#outer #main li.external_work.blurb:not(:has(blockquote.summary)):not(:has(ul.series)) > ul.tags {
  min-height: 76px !important;
}

#outer #main li.work.blurb > .header,
#outer #main li.bookmark.blurb > .header,
#outer #main li.series.blurb > .header,
#outer #main li.external-work.blurb > .header,
#outer #main li.external_work.blurb > .header {
  flex-direction: row-reverse !important;
  flex-wrap: wrap !important;
  align-items: flex-start !important;
}

#outer #main li.work.blurb > .header:after,
#outer #main li.bookmark.blurb > .header:after,
#outer #main li.series.blurb > .header:after,
#outer #main li.external-work.blurb > .header:after,
#outer #main li.external_work.blurb > .header:after {
  content: "" !important;
  display: block !important;
  order: 4 !important;
  flex: 0 0 100% !important;
  width: 100% !important;
  height: 0 !important;
  margin: 0 !important;
  padding: 0 !important;
  border: none !important;
}

#outer #main li.work.blurb > .header > h4.heading,
#outer #main li.bookmark.blurb > .header > h4.heading,
#outer #main li.series.blurb > .header > h4.heading,
#outer #main li.external-work.blurb > .header > h4.heading,
#outer #main li.external_work.blurb > .header > h4.heading {
  order: 5 !important;
  flex: 9999 1 70% !important;
  min-width: 270px !important;
}

#outer #main li.work.blurb > .header:before,
#outer #main li.bookmark.blurb > .header:before,
#outer #main li.series.blurb > .header:before,
#outer #main li.external-work.blurb > .header:before,
#outer #main li.external_work.blurb > .header:before {
  content: "" !important;
  display: block !important;
  order: 6 !important;
  flex: 0 0 16% !important;
  width: auto !important;
  min-width: 121px !important;
  height: 0 !important;
  margin: 0 !important;
  padding: 0 !important;
  border: none !important;
}

#outer #main li.work.blurb > .header > h5.fandoms,
#outer #main li.bookmark.blurb > .header > h5.fandoms,
#outer #main li.series.blurb > .header > h5.fandoms,
#outer #main li.external-work.blurb > .header > h5.fandoms,
#outer #main li.external_work.blurb > .header > h5.fandoms {
  order: 2 !important;
  flex: 9999 1 177px !important;
  min-width: 0 !important;
  padding-right: 0 !important;
}

#outer #main li.blurb > .header > .datetime,
#outer #main li.work.blurb > .header .datetime,
#outer #main li.bookmark.blurb > .header .datetime,
#outer #main li.series.blurb > .header .datetime {
  position: static !important;
  order: 1 !important;
  flex: 0 0 auto !important;
  color: #ff4a33 !important;
  font-weight: 500 !important;
}

#outer #main .blurb h5.fandoms {
  order: 2 !important;
  flex: 9999 1 177px !important;
  min-width: 0 !important;
  margin: 0 0 12px !important;
  padding-right: 0 !important;
  font-family: Unbounded,"Arial Black","Helvetica Neue",Arial,sans-serif !important;
  font-weight: 400 !important;
  font-size: 10.5px !important;
  letter-spacing: .2em !important;
}

#outer #main .blurb h5.fandoms a,
#outer #main .blurb h5.fandoms a.tag {
  color: #e5b85c !important;
}

#outer #main .blurb > .header h4.heading:not(.viewed) a:first-of-type {
  font-size: 25px !important;
  line-height: 1.2 !important;
  letter-spacing: -.01em !important;
  margin: 0 0 8px !important;
  max-width: 24em !important;
}

#outer #main .blurb > .header h4.heading a:first-of-type:hover {
  color: #e5b85c !important;
}

#outer #main .blurb h4.heading a[rel="author"],
#outer #main .blurb h4.heading a:not(:first-of-type) {
  font-family: Unbounded,"Arial Black","Helvetica Neue",Arial,sans-serif !important;
  font-weight: 400 !important;
  font-size: 11px !important;
  letter-spacing: .16em !important;
  text-transform: uppercase !important;
  color: #e5b85c !important;
}

#outer #main .blurb h4.heading a:first-of-type + a[rel="author"]:before,
#outer #main .blurb h4.heading a[rel="author"] + a[rel="author"]:before,
#outer #main .blurb h4.heading a[href*="gifts"]:before {
  color: #9a7a3c !important;
}

#outer #main li.blurb > ul.tags,
#outer #main li.blurb > ul.meta.tags,
#outer #main .blurb ul.tags.commas {
  margin: 14px 0 0 !important;
  padding: 12px 0 0 !important;
  border-top: 1px solid rgba(229,184,92,.35) !important;
  font-size: 13px !important;
  line-height: 1.7 !important;
}

#outer #main .blurb .tags li:not(:last-child):after,
#outer #main ul.tags.commas li:not(:last-child):after {
  color: #9a7a3c !important;
}

#outer #main .blurb .tags li.characters a,
#outer #main .blurb .tags li.characters a.tag {
  color: #d8ccb6 !important;
}

#outer #main li.blurb > blockquote.summary,
#outer #main li.blurb > .summary {
  margin: 12px 0 0 !important;
  max-width: 31em !important;
}

#outer #main .blurb .summary,
#outer #main .blurb .summary p,
#outer #main .blurb blockquote.userstuff,
#outer #main .blurb blockquote.userstuff p {
  color: #d8ccb6 !important;
}

#outer #main .blurb dl.stats,
#outer #main li.blurb > dl.stats {
  margin: 18px 0 0 !important;
  padding: 14px 0 0 !important;
  border-top: 1px solid rgba(229,184,92,.35) !important;
  align-items: baseline !important;
}

#outer #main .blurb dl.stats dt,
#outer #main .blurb dl.stats dt.kudos {
  color: #9a7a3c !important;
  font-weight: 500 !important;
  font-size: 9.5px !important;
  letter-spacing: .18em !important;
}

#outer #main .blurb dl.stats dd,
#outer #main .blurb dl.stats dd.kudos,
#outer #main .blurb dl.stats dd a,
#outer #main .blurb dl.stats dd a:link,
#outer #main .blurb dl.stats dd a:visited,
#outer #main .blurb dl.stats dd span,
#outer #main .blurb dl.stats dd strong {
  font-family: Unbounded,"Arial Black","Helvetica Neue",Arial,sans-serif !important;
  font-weight: 700 !important;
  font-size: 15px !important;
  letter-spacing: 0 !important;
  color: #e5b85c !important;
  margin-right: 26px !important;
}

#outer #main .blurb dl.stats dd.kudos,
#outer #main .blurb dl.stats dd.kudos a {
  color: #ff4a33 !important;
  font-size: 18px !important;
}

#outer #main li.blurb > ul.actions,
#outer #main li.blurb > p.actions {
  margin: 16px 0 0 !important;
}

#outer #main li.blurb > .user,
#outer #main li.blurb > .user.module,
#outer #main .bookmark div.user {
  margin-left: 0 !important;
  border-top: 1px solid rgba(229,184,92,.35) !important;
}

#outer #main.filtered .filters,
#outer #main .filters,
#outer #main #work-filters,
#outer #main #bookmark-filters,
#outer #main form.filters {
  padding: 20px 20px 22px !important;
}

#outer #main .filters .heading,
#outer #main .filters legend,
#outer #main #work-filters .heading,
#outer #main #work-filters legend,
#outer #main #bookmark-filters .heading,
#outer #main #bookmark-filters legend {
  font-size: 14px !important;
  letter-spacing: .22em !important;
  text-transform: uppercase !important;
}

#outer #main .filters legend:before,
#outer #main #work-filters legend:before,
#outer #main #bookmark-filters legend:before {
  content: "筛选 " !important;
  font-family: "Noto Serif SC","Songti SC","STSong","SimSun","Noto Serif CJK SC","Source Han Serif SC",serif !important;
  font-weight: 900 !important;
  font-size: 26px !important;
  letter-spacing: 0 !important;
  color: #ff4a33 !important;
  vertical-align: -3px !important;
}

#outer #main .filters h3.heading,
#outer #main #work-filters h3.heading,
#outer #main #bookmark-filters h3.heading {
  font-family: Unbounded,"Arial Black","Helvetica Neue",Arial,sans-serif !important;
  font-weight: 700 !important;
  font-size: 11px !important;
  letter-spacing: .24em !important;
  color: #e5b85c !important;
  border-top: 1px solid rgba(229,184,92,.35) !important;
  padding-top: 12px !important;
}

#outer #main .filters h3.heading:before,
#outer #main #work-filters h3.heading:before,
#outer #main #bookmark-filters h3.heading:before {
  content: "" !important;
  display: inline-block !important;
  width: 8px !important;
  height: 8px !important;
  margin: 0 8px 0 0 !important;
  background: #e2331f !important;
  vertical-align: 1px !important;
}

#outer #main .filters dt.filter-toggle,
#outer #main #work-filters dt.filter-toggle,
#outer #main #bookmark-filters dt.filter-toggle,
#outer #main .filters dt.heading h4.heading,
#outer #main .filters dl dt label,
#outer #main .filters dt.autocomplete.search label,
#outer #main .filters dt.search label,
#outer #main .filters dt.sort label,
#outer #main .filters dt.language label,
#outer #main .filters dl.range dt label {
  font-family: "JetBrains Mono","SF Mono",Menlo,Consolas,"Courier New",monospace !important;
  font-weight: 500 !important;
  color: #b9ad98 !important;
}

#outer #main .filters .expander:after,
#outer #main .filters dt.filter-toggle:after {
  color: #e5b85c !important;
}

#outer #main .filters dd.expandable,
#outer #main #work-filters dd.expandable,
#outer #main #bookmark-filters dd.expandable {
  border-bottom: 1px solid rgba(229,184,92,.2) !important;
}

#outer #main .filters .count,
#outer #main #work-filters .count {
  color: #9a7a3c !important;
}

#outer #main input[type="checkbox"],
#outer #main input[type="radio"] {
  border: 1px solid #e5b85c !important;
  background: #0c0b0b !important;
}

#outer #main input[type="checkbox"]:checked,
#outer #main input[type="radio"]:checked {
  background: #e2331f !important;
  border-color: #e2331f !important;
}

#outer #main .filters select,
#outer #main #work-filters select,
#outer #main #bookmark-filters select,
#outer #main select#work_search_sort_column,
#outer #main select#bookmark_search_sort_column {
  color: #e5b85c !important;
  border-color: #e5b85c !important;
}

#outer #main .filters dd.submit.actions input[type="submit"],
#outer #main #work-filters dd.submit input[type="submit"] {
  font-family: Unbounded,"Arial Black","Helvetica Neue",Arial,sans-serif !important;
  font-weight: 700 !important;
  font-size: 11px !important;
  letter-spacing: .2em !important;
  padding: 14px 10px !important;
  border: none !important;
  background-image: linear-gradient(135deg, transparent 10px, #e2331f 0), linear-gradient(315deg, transparent 10px, #e2331f 0), linear-gradient(#e2331f, #e2331f), linear-gradient(#e2331f, #e2331f) !important;
  background-position: top left, bottom right, top right, bottom left !important;
  background-size: 51% 51%, 51% 51%, 50% 50%, 50% 50% !important;
  background-repeat: no-repeat, no-repeat, no-repeat, no-repeat !important;
  background-color: transparent !important;
}

#outer #main .filters dd.submit.actions input[type="submit"]:hover,
#outer #main #work-filters dd.submit input[type="submit"]:hover {
  background-image: linear-gradient(135deg, transparent 10px, #e5b85c 0), linear-gradient(315deg, transparent 10px, #e5b85c 0), linear-gradient(#e5b85c, #e5b85c), linear-gradient(#e5b85c, #e5b85c) !important;
  background-position: top left, bottom right, top right, bottom left !important;
  background-size: 51% 51%, 51% 51%, 50% 50%, 50% 50% !important;
  background-repeat: no-repeat, no-repeat, no-repeat, no-repeat !important;
  background-color: transparent !important;
  color: #0c0b0b !important;
}

#outer #main .pagination a,
#outer #main .pagination li a,
#outer #main .pagination li a:link,
#outer #main .pagination li a:visited {
  border-color: rgba(229,184,92,.35) !important;
  font-family: Unbounded,"Arial Black","Helvetica Neue",Arial,sans-serif !important;
  font-weight: 700 !important;
  font-size: 13px !important;
  min-width: 34px !important;
  height: 34px !important;
}

#outer #main .pagination .current,
#outer #main .pagination li .current,
#outer #main ol.pagination .current,
#outer #main ul.pagination .current,
#outer #main ul.pagination > li.current,
#outer #main ol.pagination > li.current {
  background: #e2331f !important;
  border-color: #e2331f !important;
  color: #e5b85c !important;
  font-family: Unbounded,"Arial Black","Helvetica Neue",Arial,sans-serif !important;
  font-weight: 700 !important;
  font-size: 13px !important;
  min-width: 34px !important;
  height: 34px !important;
}

#outer #main .pagination .previous a,
#outer #main .pagination li.previous a:link,
#outer #main .pagination li.previous a:visited,
#outer #main .pagination .next a,
#outer #main .pagination li.next a:link,
#outer #main .pagination li.next a:visited {
  font-family: Unbounded,"Arial Black","Helvetica Neue",Arial,sans-serif !important;
  font-weight: 400 !important;
  font-size: 10.5px !important;
  letter-spacing: .2em !important;
  color: #e5b85c !important;
}

#outer #main .pagination,
#outer #main ol.pagination,
#outer #main ul.pagination,
#outer #main ol.pagination.actions,
#outer #main ol.pagination.actions.pagy,
#outer #main > ul.navigation.actions,
#outer #main > .navigation.actions.module > ul.navigation.actions {
  border-color: rgba(229,184,92,.35) !important;
}

#outer #main .listbox,
#outer #main li.listbox,
#outer #main .listbox.group {
  padding: 18px 22px 20px !important;
}

#outer #main dl.meta,
#outer #main dl.work.meta,
#outer #main dl.series.meta,
#outer #main dl.bookmark.meta {
  border-top: 6px solid #e2331f !important;
}

#outer #main dl.meta > dt,
#outer #main dl.work.meta > dt {
  font-family: Unbounded,"Arial Black","Helvetica Neue",Arial,sans-serif !important;
  font-weight: 700 !important;
  font-size: 10px !important;
  letter-spacing: .2em !important;
  color: #e5b85c !important;
}

#outer #main dl.meta > dd,
#outer #main dl.work.meta > dd,
#outer #main dl.meta > dd:after,
#outer #main dl.work.meta > dd:after {
  border-bottom-color: rgba(229,184,92,.3) !important;
}

#outer #main dl.meta > dd:after,
#outer #main dl.work.meta > dd:after {
  background: rgba(229,184,92,.3) !important;
}

#outer #main dl.meta dl.stats dd,
#outer #main dl.work.meta dl.stats dd,
#outer #main dl.meta dl.stats dd a,
#outer #main dl.meta dl.stats dd a:visited {
  color: #e5b85c !important;
}

#outer #main #workskin {
  padding: 40px 6% 44px !important;
}

#outer #main #workskin > .preface > .title,
#outer #main #workskin h2.title.heading {
  font-size: 44px !important;
  line-height: 1.05 !important;
  letter-spacing: -.02em !important;
  text-transform: uppercase !important;
}

#outer #main #workskin > .preface > .byline,
#outer #main #workskin .preface h3.byline,
#outer #main #workskin > .preface > .byline a {
  font-family: Unbounded,"Arial Black","Helvetica Neue",Arial,sans-serif !important;
  font-weight: 400 !important;
  font-size: 11px !important;
  letter-spacing: .16em !important;
  text-transform: uppercase !important;
  color: #e5b85c !important;
}

#outer #main #workskin > .preface > .byline:before {
  color: #9a7a3c !important;
}

#outer #main #workskin .summary.module h3.heading,
#outer #main #workskin .notes.module h3.heading,
#outer #main #workskin .preface .module h3.heading,
#outer #main #workskin .afterword h3.heading,
#outer #main #workskin .children.module h3.heading,
#outer #main #workskin .series.module h3.heading {
  font-family: Unbounded,"Arial Black","Helvetica Neue",Arial,sans-serif !important;
  font-weight: 700 !important;
  font-size: 10px !important;
  letter-spacing: .2em !important;
  color: #e5b85c !important;
}

#outer #main #workskin .summary.module,
#outer #main #workskin .notes.module,
#outer #main #workskin .preface .module,
#outer #main #workskin .afterword .module,
#outer #main #workskin .children.module,
#outer #main #workskin .series.module {
  border-top: 1px solid rgba(229,184,92,.35) !important;
}

#outer #main #workskin .summary.module blockquote,
#outer #main #workskin .notes.module blockquote,
#outer #main #workskin .preface .summary blockquote,
#outer #main #workskin .module blockquote.userstuff {
  color: #d8ccb6 !important;
}

#outer #main .chapter .title,
#outer #main #workskin .chapter .title,
#outer #main #workskin .chapter h3.title {
  position: relative !important;
  border-top: 6px solid #e2331f !important;
  padding-top: 22px !important;
  font-size: 26px !important;
  letter-spacing: -.01em !important;
  color: #e5b85c !important;
  text-transform: uppercase !important;
}

#outer #main .chapter .title a,
#outer #main #workskin .chapter .title a {
  color: #e5b85c !important;
}

#outer #main #workskin .chapter .title:before {
  content: "章" !important;
  display: block !important;
  position: absolute !important;
  top: -18px !important;
  right: 0 !important;
  font-family: "Noto Serif SC","Songti SC","STSong","SimSun","Noto Serif CJK SC","Source Han Serif SC",serif !important;
  font-weight: 900 !important;
  font-size: 120px !important;
  line-height: 1 !important;
  color: #e2331f !important;
  opacity: .22 !important;
  text-transform: none !important;
}

#outer #main #workskin .userstuff.module,
#outer #main #workskin div.userstuff[role="article"],
#outer #main #workskin .chapter .userstuff {
  padding: 0 0 0 26px !important;
  border-left: 1px solid rgba(229,184,92,.35) !important;
}

#outer #main #workskin .userstuff,
#outer #main #workskin .userstuff p,
#outer #main #workskin .userstuff li,
#outer #main #workskin .userstuff dd,
#outer #main .chapter .userstuff p {
  color: #efe4d0 !important;
  font-size: 18px !important;
  line-height: 1.7 !important;
}

#outer #main #workskin div.userstuff[role="article"] > p:first-of-type:first-letter,
#outer #main #workskin div.userstuff.module > p:first-of-type:first-letter {
  float: left !important;
  font-family: Unbounded,"Arial Black","Helvetica Neue",Arial,sans-serif !important;
  font-weight: 900 !important;
  font-size: 3.7em !important;
  line-height: .85 !important;
  margin: .06em .16em 0 0 !important;
  color: #e5b85c !important;
}

#outer #main .userstuff a,
#outer #main #workskin .userstuff a,
#outer #main #workskin .userstuff a:visited {
  color: #e5b85c !important;
  border-bottom: 1px solid rgba(229,184,92,.5) !important;
}

#outer #main .userstuff a:hover,
#outer #main #workskin .userstuff a:hover {
  color: #ff4a33 !important;
  border-bottom-color: #ff4a33 !important;
}

#outer #main .userstuff blockquote,
#outer #main #workskin .userstuff blockquote {
  border-left: 4px solid #e2331f !important;
  color: #d8ccb6 !important;
}

#outer #main #workskin .userstuff hr,
#outer #main .userstuff hr {
  border: 0 !important;
  height: 8px !important;
  width: 120px !important;
  background: repeating-linear-gradient(45deg, rgba(229,184,92,.8) 0 1px, transparent 1px 8px),
              repeating-linear-gradient(-45deg, rgba(229,184,92,.8) 0 1px, transparent 1px 8px) !important;
  margin: 2.4em 0 !important;
}

#outer #main .userstuff h1,
#outer #main .userstuff h2,
#outer #main .userstuff h3,
#outer #main .userstuff h4,
#outer #main .userstuff h5,
#outer #main .userstuff h6 {
  color: #e5b85c !important;
  text-transform: uppercase !important;
  border-bottom: 1px solid rgba(229,184,92,.35) !important;
}

#outer #main ul.chapter.actions,
#outer #main .chapter .actions {
  max-width: none !important;
  margin: 0 0 8px !important;
}

#outer #main #feedback,
#outer #main .feedback {
  border-top: 6px solid #e2331f !important;
}

#outer #main p.kudos a,
#outer #main #kudos p.kudos a,
#outer #main #kudos p.kudos a:link,
#outer #main #kudos p.kudos a:visited {
  color: #e5b85c !important;
}

#outer #main #kudo_submit,
#outer #main input#kudo_submit,
#outer #main .kudos_button {
  font-family: Unbounded,"Arial Black","Helvetica Neue",Arial,sans-serif !important;
  font-weight: 700 !important;
  letter-spacing: .2em !important;
  border: none !important;
  background-image: linear-gradient(135deg, transparent 10px, #e2331f 0), linear-gradient(315deg, transparent 10px, #e2331f 0), linear-gradient(#e2331f, #e2331f), linear-gradient(#e2331f, #e2331f) !important;
  background-position: top left, bottom right, top right, bottom left !important;
  background-size: 51% 51%, 51% 51%, 50% 50%, 50% 50% !important;
  background-repeat: no-repeat, no-repeat, no-repeat, no-repeat !important;
  background-color: transparent !important;
}

#outer #main #kudo_submit:hover,
#outer #main input#kudo_submit:hover,
#outer #main .kudos_button:hover {
  background-image: linear-gradient(135deg, transparent 10px, #e5b85c 0), linear-gradient(315deg, transparent 10px, #e5b85c 0), linear-gradient(#e5b85c, #e5b85c), linear-gradient(#e5b85c, #e5b85c) !important;
  background-position: top left, bottom right, top right, bottom left !important;
  background-size: 51% 51%, 51% 51%, 50% 50%, 50% 50% !important;
  background-repeat: no-repeat, no-repeat, no-repeat, no-repeat !important;
  background-color: transparent !important;
  color: #0c0b0b !important;
}

#outer #main li.comment,
#outer #main div.comment,
#outer #main .inbox li.comment,
#outer #main ol.thread li.comment,
#outer #main ul.thread li.comment,
#outer #main ol.thread li.odd,
#outer #main ol.thread li.even,
#outer #main ul.thread li.odd,
#outer #main ul.thread li.even {
  border-top: 1px solid rgba(229,184,92,.35) !important;
}

#outer #main ol.thread ol.thread,
#outer #main ul.thread ul.thread {
  border-left: 3px solid #e2331f !important;
}

#outer #main li.comment .byline a,
#outer #main li.comment h4.heading a,
#outer #main .post.comment h4.heading .byline {
  color: #e5b85c !important;
  font-family: Unbounded,"Arial Black","Helvetica Neue",Arial,sans-serif !important;
  font-weight: 700 !important;
  font-size: 13px !important;
}

#outer #main li.comment .icon,
#outer #main div.comment .icon,
#outer #main .inbox .icon {
  border: 1px solid #e5b85c !important;
}

#outer #main .post.comment,
#outer #main div.post.comment,
#outer #main #add_comment_placeholder .post.comment {
  padding: 18px 22px 20px !important;
}

#outer #main input[type="text"],
#outer #main input[type="password"],
#outer #main input[type="email"],
#outer #main input[type="url"],
#outer #main input[type="search"],
#outer #main input[type="tel"],
#outer #main input[type="number"],
#outer #main input[type="date"],
#outer #main input[type="datetime-local"],
#outer #main textarea,
#outer #main select,
#outer #main textarea.comment_form,
#outer #main textarea.observe_textlength {
  border-color: #9a7a3c !important;
}

#outer #main input:focus,
#outer #main textarea:focus,
#outer #main select:focus {
  border-color: #e5b85c !important;
}

#outer #footer,
#outer #footer.region,
#footer,
#footer.region {
  flex: 0 0 100% !important;
  order: 2 !important;
  box-sizing: border-box !important;
  margin: 0 !important;
  padding: 26px 44px 60px 220px !important;
  border: none !important;
}

#outer #footer > ul,
#outer #footer ul.navigation,
#outer #footer > ul.module {
  border-top: 1px solid rgba(229,184,92,.35) !important;
  padding-top: 26px !important;
}

#outer #footer:before {
  content: "AO3 · 朱漆 · 档案" !important;
  display: block !important;
  margin: 0 0 18px !important;
  font-family: Unbounded,"Arial Black","Helvetica Neue",Arial,sans-serif !important;
  font-weight: 900 !important;
  font-size: 22px !important;
  letter-spacing: .02em !important;
  color: #e2331f !important;
}

#outer #footer .heading,
#outer #footer h3.heading,
#outer #footer h4.heading,
#footer .heading,
#footer h4.heading {
  color: #e5b85c !important;
  font-family: Unbounded,"Arial Black","Helvetica Neue",Arial,sans-serif !important;
  font-weight: 700 !important;
  font-size: 10.5px !important;
  letter-spacing: .24em !important;
}

#outer #footer a:hover,
#outer #footer a:focus,
#footer a:hover,
#outer #footer .menu li button:hover {
  color: #e5b85c !important;
}

#outer #main.stats-index dl.statistics.meta.group,
#outer #main.stats-index div.wrapper > dl.statistics.meta.group {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: stretch !important;
  min-width: 0 !important;
  margin: 2em 0 !important;
  padding: 0 !important;
  border: none !important;
  border-top: 6px solid #e2331f !important;
  border-bottom: 3px double rgba(229,184,92,.55) !important;
  background: #151313 !important;
  overflow: hidden !important;
}

#outer #main.stats-index dl.statistics.meta.group > dt {
  order: 0 !important;
  display: block !important;
  flex: 1 1 112px !important;
  box-sizing: border-box !important;
  width: auto !important;
  min-width: 0 !important;
  max-width: none !important;
  min-height: 92px !important;

  margin: 0 0 0 -1px !important;
  padding: 12px 8px 0 12px !important;
  border: none !important;
  border-left: 1px solid rgba(229,184,92,.26) !important;
  border-top: 1px solid rgba(229,184,92,.2) !important;
  background-color: transparent !important;
  background-image: linear-gradient(#1a1616, #1a1616), linear-gradient(rgba(229,184,92,.22), rgba(229,184,92,.22)), repeating-linear-gradient(180deg, transparent 0 13px, rgba(229,184,92,.055) 13px 14px) !important;
  background-position: 0 0, 0 40px, 0 41px !important;
  background-size: 100% 40px, 100% 1px, 100% 100% !important;
  background-repeat: no-repeat, no-repeat, no-repeat !important;
  color: #9a7a3c !important;
  font-family: "JetBrains Mono","SF Mono",Menlo,Consolas,"Courier New",monospace !important;
  font-weight: 700 !important;
  font-size: 9px !important;
  line-height: 1.45 !important;
  letter-spacing: .09em !important;
  text-align: left !important;
  text-transform: uppercase !important;
  word-wrap: break-word !important;
}

#outer #main.stats-index dl.statistics.meta.group > dd {
  order: 0 !important;
  display: flex !important;
  justify-content: flex-end !important;
  align-items: flex-end !important;
  align-self: flex-end !important;
  flex: 0 0 0px !important;
  box-sizing: content-box !important;
  width: 0 !important;
  min-width: 0 !important;
  max-width: none !important;

  margin: 0 13px 0 -13px !important;
  padding: 0 0 15px !important;
  border: none !important;
  background: none !important;
  color: #efe4d0 !important;
  font-family: Unbounded,"Arial Black","Helvetica Neue",Arial,sans-serif !important;
  font-weight: 700 !important;
  font-size: 16px !important;
  line-height: 1 !important;
  letter-spacing: -.03em !important;
  white-space: nowrap !important;
}

#outer #main.stats-index dl.statistics.meta.group > dt.kudos,
#outer #main.stats-index dl.statistics.meta.group > dt:last-of-type {
  color: #e5b85c !important;
  box-shadow: inset 0 3px 0 #e5b85c !important;
}

#outer #main.stats-index dl.statistics.meta.group > dd.kudos,
#outer #main.stats-index dl.statistics.meta.group > dd:last-of-type {
  color: #ff4a33 !important;
}

#outer #main.stats-index #stat_chart {
  position: relative !important;
  padding: 20px 16px 8px !important;
  border: 1px solid rgba(229,184,92,.3) !important;
  border-top: 6px solid #e2331f !important;
  background-color: #151313 !important;
  background-image: linear-gradient(rgba(229,184,92,.045) 1px, transparent 1px), linear-gradient(90deg, rgba(229,184,92,.045) 1px, transparent 1px) !important;
  background-position: 0 0, 0 0 !important;
  background-size: 100% 19px, 19px 100% !important;
  background-repeat: repeat, repeat !important;
}

#outer #main.stats-index #stat_chart svg rect[fill="#993333"] {
  fill: #e2331f !important;
}

#outer #main.stats-index #stat_chart svg rect[fill="#993333"]:hover {
  fill: #ff4a33 !important;
}

#outer #main.stats-index #stat_chart svg g rect[fill="#cccccc"] {
  fill: rgba(229,184,92,.17) !important;
}

#outer #main.stats-index #stat_chart svg g rect[fill="#333333"] {
  fill: #e5b85c !important;
}

#outer #main.stats-index #stat_chart svg text {
  fill: #b9ad98 !important;
  font-family: "JetBrains Mono","SF Mono",Menlo,Consolas,"Courier New",monospace !important;
  font-size: 10.5px !important;
  letter-spacing: .05em !important;
}

#outer #main.stats-index #stat_chart svg path[fill="#ffffff"] {
  fill: #241c1a !important;
}

#outer #main.stats-index #stat_chart svg path[fill="#ffffff"] ~ g text {
  fill: #efe4d0 !important;
  font-size: 11px !important;
}

#outer #main.stats-index #stat_chart svg path[fill="#ffffff"] ~ g text[font-weight="bold"] {
  fill: #e5b85c !important;
}

#outer #main.stats-index ul.statistics.index {
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main.stats-index ul.statistics.index > li.fandom.listbox,
#outer #main ul.statistics.index > li.fandom.listbox {
  position: relative !important;
  margin: 0 0 26px !important;
  padding: 0 24px 6px 64px !important;
  border: 1px solid rgba(229,184,92,.3) !important;
  box-shadow: none !important;
  background-color: #151313 !important;
  background-image: repeating-linear-gradient(180deg, transparent 0 30px, #e5b85c 30px 32px), linear-gradient(#e5b85c, #e5b85c), linear-gradient(rgba(229,184,92,.45), rgba(229,184,92,.45)), linear-gradient(#1f1918, #1f1918) !important;
  background-position: 0 0, 23px 0, 40px 0, 0 0 !important;
  background-size: 24px 100%, 1px 100%, 1px 100%, 40px 100% !important;
  background-repeat: no-repeat, no-repeat, no-repeat, no-repeat !important;
}

#outer #main.stats-index ul.statistics.index > li.fandom.listbox:before,
#outer #main ul.statistics.index > li.fandom.listbox:before {
  content: none !important;
  display: none !important;
}

#outer #main.stats-index ul.statistics.index > li.fandom > h5.heading {
  display: inline-block !important;
  margin: -1px 0 12px !important;
  padding: 10px 16px 9px !important;
  border: none !important;
  background: #efe4d0 !important;
  box-shadow: inset 0 0 0 3px #efe4d0, inset 0 0 0 4px #e2331f !important;
  color: #151313 !important;
  font-family: Unbounded,"Arial Black","Helvetica Neue",Arial,sans-serif !important;
  font-weight: 700 !important;
  font-size: 11px !important;
  line-height: 1.3 !important;
  letter-spacing: .12em !important;
  text-transform: uppercase !important;
}

#outer #main.stats-index ul.statistics.index > li.fandom > ul.index > li {
  width: auto !important;
  margin: 0 !important;
  padding: 13px 0 11px !important;
  border: none !important;
  border-top: 1px dashed rgba(229,184,92,.25) !important;
  background: transparent !important;
}

#outer #main.stats-index ul.statistics.index > li.fandom > ul.index > li:first-child {
  border-top: none !important;
}

#outer #main.stats-index ul.statistics.index > li.fandom > ul.index > li > dl {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: baseline !important;
  justify-content: space-between !important;
  column-gap: 0 !important;
  width: auto !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main.stats-index ul.statistics.index > li.fandom > ul.index > li > dl > dt {
  flex: 1 1 100% !important;
  margin: 0 0 6px !important;
  padding: 0 !important;
  border: none !important;
}

#outer #main.stats-index ul.statistics.index > li.fandom > ul.index > li > dl > dt > a {
  color: #efe4d0 !important;
  font-family: "Space Grotesk","Helvetica Neue",Helvetica,Arial,sans-serif !important;
  font-weight: 600 !important;
  font-size: 15.5px !important;
  line-height: 1.35 !important;
  text-decoration: none !important;
}

#outer #main.stats-index ul.statistics.index > li.fandom > ul.index > li > dl > dt > a:hover {
  color: #ff4a33 !important;
}

#outer #main.stats-index ul.statistics.index > li.fandom span.words {
  margin-left: 8px !important;
  color: #9a7a3c !important;
  font-family: "JetBrains Mono","SF Mono",Menlo,Consolas,"Courier New",monospace !important;
  font-weight: 400 !important;
  font-size: 10px !important;
  line-height: 1 !important;
  letter-spacing: .1em !important;
  text-transform: uppercase !important;
}

#outer #main.stats-index ul.statistics.index > li.fandom > ul.index > li > dl > dd {
  flex: 0 1 auto !important;
  margin: 0 !important;
  padding: 0 !important;
  border: none !important;
  background: transparent !important;
  text-align: left !important;
}

#outer #main.stats-index ul.statistics.index > li.fandom dl.stats {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: baseline !important;
  margin: 0 !important;
  padding: 0 !important;
  text-align: left !important;
}

#outer #main.stats-index ul.statistics.index > li.fandom dl.stats dt {
  display: inline !important;
  margin: 0 6px 0 0 !important;
  padding: 0 !important;
  border: none !important;
  color: #9a7a3c !important;
  font-family: "JetBrains Mono","SF Mono",Menlo,Consolas,"Courier New",monospace !important;
  font-weight: 500 !important;
  font-size: 9px !important;
  line-height: 2 !important;
  letter-spacing: .15em !important;
  text-transform: uppercase !important;
}

#outer #main.stats-index ul.statistics.index > li.fandom dl.stats dd {
  display: inline !important;
  margin: 0 18px 0 0 !important;
  padding: 0 !important;
  border: none !important;
  background: transparent !important;
  color: #e5b85c !important;
  font-family: Unbounded,"Arial Black","Helvetica Neue",Arial,sans-serif !important;
  font-weight: 700 !important;
  font-size: 13px !important;
  line-height: 1.5 !important;
}

#outer #main.stats-index ul.statistics.index > li.fandom dl.stats dd.hits {
  color: #ff4a33 !important;
}

#outer #main.stats-index ul.statistics.index > li.fandom dl.stats dd:last-child {
  margin-right: 0 !important;
}

#outer #main .splash div.favorite.module > ul {
  display: flex !important;
  flex-wrap: wrap !important;
  margin: 0 !important;
  padding: 0 !important;
  list-style: none !important;
  overflow: hidden !important;
  border: 3px solid #9a7a3c !important;
  background: #100e0e !important;
  box-shadow: inset 0 0 0 4px #151313, inset 0 0 0 5px rgba(229,184,92,.22) !important;
}

#outer #main .splash div.favorite.module > ul > li {
  position: relative !important;
  display: flex !important;
  flex: 1 1 33% !important;
  float: none !important;
  box-sizing: border-box !important;
  width: auto !important;
  min-height: 88px !important;
  margin: -3px 0 0 -3px !important;
  padding: 16px 18px !important;
  border: none !important;
  border-top: 3px solid #9a7a3c !important;
  border-left: 3px solid #9a7a3c !important;
  background: #100e0e !important;
  box-shadow: inset 0 12px 16px -12px rgba(229,184,92,.22) !important;
}

#outer #main .splash div.favorite.module > ul > li:nth-child(6n+1) {
  flex: 1 1 38% !important;
  align-items: flex-end !important;
}

#outer #main .splash div.favorite.module > ul > li:nth-child(6n+2) {
  flex: 1 1 27% !important;
  align-items: flex-start !important;
}

#outer #main .splash div.favorite.module > ul > li:nth-child(6n+3) {
  flex: 1 1 35% !important;
  align-items: center !important;
  justify-content: center !important;
}

#outer #main .splash div.favorite.module > ul > li:nth-child(6n+4) {
  flex: 1 1 24% !important;
  align-items: center !important;
  min-height: 74px !important;
}

#outer #main .splash div.favorite.module > ul > li:nth-child(6n+5) {
  flex: 1 1 42% !important;
  align-items: flex-end !important;
  justify-content: flex-end !important;
  min-height: 74px !important;
}

#outer #main .splash div.favorite.module > ul > li:nth-child(6n) {
  flex: 1 1 34% !important;
  align-items: flex-start !important;
  min-height: 74px !important;
}

#outer #main .splash div.favorite.module > ul > li:nth-child(6n+2):after {
  content: "" !important;
  display: block !important;
  position: absolute !important;
  left: 0 !important;
  bottom: 26% !important;
  width: 52% !important;
  height: 3px !important;
  background: #9a7a3c !important;
}

#outer #main .splash div.favorite.module > ul > li:nth-child(6n+5):after {
  content: "" !important;
  display: block !important;
  position: absolute !important;
  left: 24% !important;
  top: 0 !important;
  width: 3px !important;
  height: 48% !important;
  background: #9a7a3c !important;
}

#outer #main .splash div.favorite.module > ul > li > a,
#outer #main .splash div.favorite.module > ul > li > a.tag {
  position: relative !important;
  z-index: 1 !important;
  display: inline-block !important;
  padding: 0 3px 9px !important;
  background: #100e0e !important;
  color: #efe4d0 !important;
  font-family: "Space Grotesk","Helvetica Neue",Helvetica,Arial,sans-serif !important;
  font-weight: 600 !important;
  font-size: 14.5px !important;
  line-height: 1.3 !important;
  text-decoration: none !important;
}

#outer #main .splash div.favorite.module > ul > li > a:after {
  content: "" !important;
  display: block !important;
  position: absolute !important;
  left: -2px !important;
  right: -2px !important;
  bottom: 0 !important;
  height: 4px !important;
  background: #e2331f !important;
  box-shadow: 0 2px 0 #6e140b !important;
}

#outer #main .splash div.favorite.module > ul > li > a:hover,
#outer #main .splash div.favorite.module > ul > li > a:focus {
  color: #ff4a33 !important;
  text-decoration: none !important;
}

#outer #main .splash div.latest.messages ul.comment {
  margin: 0 !important;
  padding: 0 !important;
  border: none !important;
  background: transparent !important;
  list-style: none !important;
}

#outer #main .splash div.latest.messages ul.comment > li.comment {

  display: flow-root;
  position: relative !important;
  float: none !important;
  width: auto !important;
  min-height: 86px !important;
  margin: 0 0 12px !important;
  padding: 15px 42px 15px 86px !important;
  border: none !important;
  border-top: 3px double rgba(226,51,31,.6) !important;
  border-bottom: 3px double rgba(226,51,31,.6) !important;
  background-color: #151313 !important;
  background-image: repeating-linear-gradient(90deg, transparent 0 27px, rgba(226,51,31,.11) 27px 28px) !important;
  box-shadow: none !important;
}

#outer #main .splash div.latest.messages ul.comment > li.comment:after {
  content: "" !important;
  display: block !important;
  position: absolute !important;
  top: 16px !important;
  right: 17px !important;
  width: 11px !important;
  height: 11px !important;
  clear: none !important;
  visibility: visible !important;
  background: #e2331f !important;
  transform: rotate(45deg) !important;
  box-shadow: 0 0 0 2px #151313, 0 0 0 3px rgba(226,51,31,.65) !important;
}

#outer #main .splash div.latest.messages ul.comment > li.comment div.icon {
  position: absolute !important;
  top: 15px !important;
  left: 17px !important;
  float: none !important;
  width: 52px !important;
  height: 52px !important;
  margin: 0 !important;
}

#outer #main .splash div.latest.messages ul.comment > li.comment h4.heading.byline {
  margin: 0 !important;
  padding: 0 !important;
  border: none !important;
  background: transparent !important;
  color: #9a7a3c !important;
  font-family: "JetBrains Mono","SF Mono",Menlo,Consolas,"Courier New",monospace !important;
  font-weight: 700 !important;
  font-size: 10px !important;
  line-height: 1.5 !important;
  letter-spacing: .12em !important;
  text-transform: uppercase !important;
}

#outer #main .splash div.latest.messages ul.comment > li.comment h4.heading.byline a {
  color: #e5b85c !important;
  font-family: inherit !important;
  font-size: inherit !important;
  letter-spacing: inherit !important;
}

#outer #main .splash div.latest.messages ul.comment > li.comment h4.heading.byline a + a {
  color: #efe4d0 !important;
}

#outer #main .splash div.latest.messages ul.comment > li.comment h4.heading.byline a:hover {
  color: #ff4a33 !important;
}

#outer #main .splash div.latest.messages ul.comment > li.comment h4.heading.byline .datetime {
  display: block !important;
  float: none !important;
  margin: 2px 0 7px !important;
  padding: 0 !important;
  border: none !important;
  color: #9a7a3c !important;
  font-family: "JetBrains Mono","SF Mono",Menlo,Consolas,"Courier New",monospace !important;
  font-weight: 400 !important;
  font-size: 9.5px !important;
  line-height: 1.4 !important;
  letter-spacing: .12em !important;
}

#outer #main .splash div.latest.messages ul.comment > li.comment blockquote.userstuff,
#outer #main .splash div.latest.messages ul.comment > li.comment blockquote.userstuff p {
  margin: 0 !important;
  padding: 0 !important;
  border: none !important;
  background: transparent !important;
  color: #efe4d0 !important;
  font-family: "Space Grotesk","Helvetica Neue",Helvetica,Arial,sans-serif !important;
  font-weight: 400 !important;
  font-size: 14.5px !important;
  line-height: 1.55 !important;
  letter-spacing: 0 !important;
  text-transform: none !important;
}

#outer #main .splash div.latest.messages ul.comment > li.comment blockquote.userstuff p + p {
  margin-top: .6em !important;
}

#outer #main .splash div.latest.messages ul.comment > li.comment ul.actions {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: center !important;
  justify-content: flex-start !important;
  float: none !important;
  margin: 14px 0 0 !important;
  padding: 0 !important;
  border: none !important;
  background: transparent !important;
}

#outer #main .splash div.latest.messages ul.comment > li.comment ul.actions li {
  display: inline-block !important;
  float: none !important;
  margin: 0 18px 4px 0 !important;
  padding: 0 !important;
  border: none !important;
  background: transparent !important;
}

#outer #main .splash div.latest.messages ul.comment > li.comment ul.actions form {
  display: inline !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main .splash div.latest.messages ul.comment > li.comment ul.actions a,
#outer #main .splash div.latest.messages ul.comment > li.comment ul.actions input[type="submit"],
#outer #main .splash div.latest.messages ul.comment > li.comment ul.actions button {
  display: inline-block !important;
  width: auto !important;
  min-width: 0 !important;
  height: auto !important;
  margin: 0 !important;
  padding: 0 0 3px !important;
  border: none !important;
  border-bottom: 2px solid #e5b85c !important;
  border-radius: 0 !important;
  background: transparent !important;
  background-image: none !important;
  box-shadow: none !important;
  color: #e5b85c !important;
  font-family: Unbounded,"Arial Black","Helvetica Neue",Arial,sans-serif !important;
  font-weight: 700 !important;
  font-size: 10px !important;
  line-height: 1.2 !important;
  letter-spacing: .18em !important;
  text-transform: uppercase !important;
  cursor: pointer !important;
}

#outer #main .splash div.latest.messages ul.comment > li.comment ul.actions a:hover,
#outer #main .splash div.latest.messages ul.comment > li.comment ul.actions input[type="submit"]:hover,
#outer #main .splash div.latest.messages ul.comment > li.comment ul.actions button:hover {
  color: #ff4a33 !important;
  border-bottom-color: #ff4a33 !important;
  background: transparent !important;
}

#outer #main .splash h3.heading span.title {
  margin: 0 !important;
  padding: 0 !important;
  border: none !important;
  background: transparent !important;
  font-size: 1em !important;
}

#outer #main .splash h3.heading span.link {
  float: right !important;
  margin: 6px 0 0 12px !important;
  font-family: "JetBrains Mono","SF Mono",Menlo,Consolas,"Courier New",monospace !important;
  font-weight: 700 !important;
  font-size: 10px !important;
  line-height: 1.4 !important;
  letter-spacing: .16em !important;
  text-transform: uppercase !important;
}

#outer #main .splash h3.heading span.link a {
  color: #e5b85c !important;
  font-family: inherit !important;
  font-size: inherit !important;
  line-height: inherit !important;
  letter-spacing: inherit !important;
}

#outer #main .splash h3.heading span.link a:hover {
  color: #ff4a33 !important;
}

#outer #main .splash > div.news.module,
#outer #main .splash > div.latest.news,
#outer #main .splash > div.social.module {
  order: 4 !important;
  display: block !important;
  float: none !important;
  clear: none !important;
  flex: 1 1 340px !important;
  align-self: stretch !important;
  box-sizing: border-box !important;
  width: auto !important;
  min-width: 0 !important;
  max-width: none !important;
  margin: 2.4em 0 0 !important;
  padding: 20px 24px 24px !important;
  border: 1px solid rgba(229,184,92,.3) !important;
  border-top: 6px solid #e2331f !important;
  background: #151313 !important;
  text-align: left !important;
}

#outer #main .splash ul.news,
#outer #main .splash ul.news.index {
  display: block !important;
  margin: 0 !important;
  padding: 0 !important;
  border: none !important;
  background: none !important;
  list-style: none !important;
}

#outer #main .splash ul.news > li,
#outer #main .splash ul.news > li.post {
  display: block !important;
  float: none !important;
  margin: 0 !important;
  padding: 16px 0 !important;
  border: none !important;
  border-bottom: 1px solid rgba(229,184,92,.2) !important;
  background: none !important;
}

#outer #main .splash ul.news > li:first-child {
  padding-top: 2px !important;
}

#outer #main .splash ul.news > li:last-child {
  padding-bottom: 0 !important;
  border-bottom: none !important;
}

#outer #main .splash ul.news li div.header,
#outer #main .splash ul.news li .header.module {
  display: block !important;
  position: static !important;
  float: none !important;
  width: auto !important;
  min-height: 0 !important;
  margin: 0 !important;
  padding: 0 !important;
  border: none !important;
  background: none !important;
}

#outer #main .splash ul.news li h4.heading {
  margin: 0 0 6px !important;
  padding: 0 !important;
  border: none !important;
  background: none !important;
  color: #efe4d0 !important;
  font-family: "Space Grotesk","Helvetica Neue",Helvetica,Arial,sans-serif !important;
  font-weight: 700 !important;
  font-size: 17px !important;
  line-height: 1.35 !important;
  letter-spacing: 0 !important;
  text-transform: none !important;
}

#outer #main .splash ul.news li h4.heading a {
  color: #efe4d0 !important;
  font: inherit !important;
  line-height: inherit !important;
  text-decoration: none !important;
}

#outer #main .splash ul.news li h4.heading a:hover,
#outer #main .splash ul.news li h4.heading a:focus {
  color: #ff4a33 !important;
}

#outer #main .splash ul.news li p.meta {
  margin: 0 0 9px !important;
  padding: 0 !important;
  border: none !important;
  background: none !important;
  color: #9a7a3c !important;
  font-family: "JetBrains Mono","SF Mono",Menlo,Consolas,"Courier New",monospace !important;
  font-weight: 500 !important;
  font-size: 9.5px !important;
  line-height: 1.5 !important;
  letter-spacing: .12em !important;
  text-transform: uppercase !important;
}

#outer #main .splash ul.news li p.meta span.published {
  color: #e5b85c !important;
}

#outer #main .splash ul.news li p.meta span.comments:before {
  content: "◆" !important;
  display: inline-block !important;
  margin: 0 9px !important;
  color: #9a7a3c !important;
  font-size: 7px !important;
  vertical-align: 1px !important;
}

#outer #main .splash ul.news li p.meta a {
  color: #e5b85c !important;
  font: inherit !important;
  line-height: inherit !important;
  text-decoration: none !important;
}

#outer #main .splash ul.news li blockquote.userstuff,
#outer #main .splash ul.news li blockquote.userstuff p {
  float: none !important;
  width: auto !important;
  margin: 0 !important;
  padding: 0 !important;
  border: none !important;
  background: none !important;
  color: #d8ccb6 !important;
  font-family: "Space Grotesk","Helvetica Neue",Helvetica,Arial,sans-serif !important;
  font-size: 14.5px !important;
  line-height: 1.6 !important;
}

#outer #main .splash ul.news li blockquote.userstuff p + p {
  margin-top: .6em !important;
}

#outer #main .splash ul.news li p.jump {
  clear: both !important;
  margin: 10px 0 0 !important;
  padding: 0 !important;
  border: none !important;
  background: none !important;
  text-align: right !important;
}

#outer #main .splash ul.news li p.jump a,
#outer #main .splash ul.news li p.meta a:hover,
#outer #main .splash .social p.note a {
  text-decoration: none !important;
}

#outer #main .splash ul.news li p.jump a {
  display: inline-block !important;
  padding: 0 0 3px !important;
  border-bottom: 2px solid #e5b85c !important;
  color: #e5b85c !important;
  font-family: "JetBrains Mono","SF Mono",Menlo,Consolas,"Courier New",monospace !important;
  font-weight: 700 !important;
  font-size: 10px !important;
  line-height: 1.2 !important;
  letter-spacing: .16em !important;
  text-transform: uppercase !important;
}

#outer #main .splash ul.news li p.jump a:hover,
#outer #main .splash ul.news li p.jump a:focus,
#outer #main .splash ul.news li p.meta a:hover {
  color: #ff4a33 !important;
  border-bottom-color: #ff4a33 !important;
}

#outer #main .splash > div.social.module {
  display: flex !important;
  flex-direction: column !important;
}

#outer #main .splash .social p.note {
  margin: 0 0 18px !important;
  padding: 0 !important;
  border: none !important;
  background: none !important;
  color: #d8ccb6 !important;
  font-family: "Space Grotesk","Helvetica Neue",Helvetica,Arial,sans-serif !important;
  font-size: 14.5px !important;
  line-height: 1.6 !important;
  text-align: left !important;
}

#outer #main .splash .social p.note a {
  color: #e5b85c !important;
  border-bottom: 1px solid rgba(229,184,92,.5) !important;
}

#outer #main .splash .social p.note a:hover {
  color: #ff4a33 !important;
  border-bottom-color: #ff4a33 !important;
}

#outer #main .splash .social ul {
  display: flex !important;
  flex: 1 1 auto !important;
  flex-wrap: wrap !important;
  align-items: stretch !important;
  align-content: stretch !important;
  margin: 0 -12px -12px 0 !important;
  padding: 0 !important;
  border: none !important;
  background: none !important;
  list-style: none !important;
  text-align: left !important;
}

#outer #main .splash .social ul > li {
  display: flex !important;
  float: none !important;
  flex: 1 1 150px !important;
  min-height: 130px !important;
  margin: 0 12px 12px 0 !important;
  padding: 0 !important;
  border: none !important;
  background: none !important;
}

#outer #main .splash .social a.resp-sharing-button__link,
#outer #main .splash .social li a {
  display: flex !important;
  flex: 1 1 auto !important;
  margin: 0 !important;
  padding: 0 !important;
  border: none !important;
  background: none !important;
  line-height: 1.2 !important;
  text-decoration: none !important;
}

#outer #main .splash .social .resp-sharing-button {
  display: flex !important;
  flex: 1 1 auto !important;
  flex-direction: column !important;
  align-items: center !important;
  justify-content: center !important;
  box-sizing: border-box !important;
  width: auto !important;
  margin: 0 !important;
  padding: 22px 16px !important;
  border: 1px solid rgba(229,184,92,.6) !important;
  border-radius: 0 !important;

  background-color: #0c0b0b !important;
  background-image: repeating-linear-gradient(45deg, rgba(229,184,92,.06) 0 1px, transparent 1px 9px), repeating-linear-gradient(-45deg, rgba(229,184,92,.06) 0 1px, transparent 1px 9px) !important;
  box-shadow: inset 0 0 0 5px #0c0b0b, inset 0 0 0 6px rgba(229,184,92,.28) !important;
  color: #efe4d0 !important;
  font-family: "JetBrains Mono","SF Mono",Menlo,Consolas,"Courier New",monospace !important;
  font-weight: 700 !important;
  font-size: 12px !important;
  line-height: 1.2 !important;
  letter-spacing: .18em !important;
  text-transform: uppercase !important;
  text-decoration: none !important;
}

#outer #main .splash .social .resp-sharing-button__icon {
  display: block !important;
  flex: 0 0 auto !important;
  width: 44px !important;
  height: 44px !important;
  margin: 0 0 14px !important;
  padding: 0 !important;
  border: none !important;
  background: none !important;
}

#outer #main .splash .social .resp-sharing-button__icon svg {
  display: block !important;
  width: 44px !important;
  height: 44px !important;
  margin: 0 !important;
  fill: #e5b85c !important;
}

#outer #main .splash .social .resp-sharing-button__icon svg path {
  fill: #e5b85c !important;
}

#outer #main .splash .social a:hover .resp-sharing-button,
#outer #main .splash .social a:focus .resp-sharing-button {
  border-color: #ff4a33 !important;
  color: #ff4a33 !important;
}

#outer #main .splash .social a:hover .resp-sharing-button__icon svg,
#outer #main .splash .social a:hover .resp-sharing-button__icon svg path,
#outer #main .splash .social a:focus .resp-sharing-button__icon svg,
#outer #main .splash .social a:focus .resp-sharing-button__icon svg path {
  fill: #ff4a33 !important;
}

#outer #main li.blurb,
#outer #main .index li.blurb,
#outer #main ol.index > li.blurb,
#outer #main ul.index > li.blurb,
#outer #main li.blurb:nth-of-type(odd),
#outer #main li.blurb:nth-of-type(even),
#outer #main ul.series.index li.blurb,
#outer #main li.series.blurb {
  border: 1px solid rgba(229,184,92,.26) !important;
  background-color: #151313 !important;
  background-image: radial-gradient(circle at 5px 5px, #151313 0 1.3px, transparent 1.9px), radial-gradient(circle at 5px 5px, #151313 0 1.3px, transparent 1.9px), radial-gradient(circle at 5px 5px, #151313 0 1.3px, transparent 1.9px), radial-gradient(circle at 5px 5px, #151313 0 1.3px, transparent 1.9px), linear-gradient(#e5b85c, #e5b85c), linear-gradient(#e5b85c, #e5b85c), linear-gradient(#e5b85c, #e5b85c), linear-gradient(#e5b85c, #e5b85c), linear-gradient(#e5b85c, #e5b85c), linear-gradient(#e5b85c, #e5b85c), linear-gradient(#e5b85c, #e5b85c), linear-gradient(#e5b85c, #e5b85c), linear-gradient(#e5b85c, #e5b85c), linear-gradient(#e5b85c, #e5b85c), linear-gradient(#e5b85c, #e5b85c), linear-gradient(#e5b85c, #e5b85c) !important;
  background-position: top left, top right, bottom left, bottom right, top left, top right, bottom left, bottom right, top left, top left, top right, top right, bottom left, bottom left, bottom right, bottom right !important;
  background-size: 10px 10px, 10px 10px, 10px 10px, 10px 10px, 10px 10px, 10px 10px, 10px 10px, 10px 10px, 36px 2px, 2px 36px, 36px 2px, 2px 36px, 36px 2px, 2px 36px, 36px 2px, 2px 36px !important;
  background-repeat: no-repeat, no-repeat, no-repeat, no-repeat, no-repeat, no-repeat, no-repeat, no-repeat, no-repeat, no-repeat, no-repeat, no-repeat, no-repeat, no-repeat, no-repeat, no-repeat !important;
}

#outer #main li.blurb:before {
  content: none !important;
  display: none !important;
}

#outer #main li.blurb.draft,
#outer #main li.blurb.draft:nth-of-type(odd),
#outer #main li.blurb.draft:nth-of-type(even),
#outer #main ol.index > li.blurb.draft,
#outer #main ul.index > li.blurb.draft {
  border-color: rgba(226,51,31,.55) !important;
  background-image: radial-gradient(circle at 5px 5px, #151313 0 1.3px, transparent 1.9px), radial-gradient(circle at 5px 5px, #151313 0 1.3px, transparent 1.9px), radial-gradient(circle at 5px 5px, #151313 0 1.3px, transparent 1.9px), radial-gradient(circle at 5px 5px, #151313 0 1.3px, transparent 1.9px), linear-gradient(#e2331f, #e2331f), linear-gradient(#e2331f, #e2331f), linear-gradient(#e2331f, #e2331f), linear-gradient(#e2331f, #e2331f), linear-gradient(#e2331f, #e2331f), linear-gradient(#e2331f, #e2331f), linear-gradient(#e2331f, #e2331f), linear-gradient(#e2331f, #e2331f), linear-gradient(#e2331f, #e2331f), linear-gradient(#e2331f, #e2331f), linear-gradient(#e2331f, #e2331f), linear-gradient(#e2331f, #e2331f) !important;
}

#outer #main li.blurb:has(dl.stats:last-child) {
  padding-bottom: 0 !important;
}

#outer #main li.blurb > .header.module > p.datetime,
#outer #main li.blurb > div.header > p.datetime {
  margin: 0 0 12px 14px !important;
  padding: 5px 7px 4px !important;
  border: 1px solid rgba(229,184,92,.45) !important;
  background: #151313 !important;
  color: #e5b85c !important;
  font-family: "JetBrains Mono","SF Mono",Menlo,Consolas,"Courier New",monospace !important;
  font-weight: 500 !important;
  font-size: 9.5px !important;
  line-height: 1 !important;
  letter-spacing: .12em !important;
  text-transform: uppercase !important;
}

#outer #main li.blurb > ul.tags {
  margin: 16px 0 0 !important;
  padding: 13px 0 0 !important;
  border-top: 1px solid rgba(229,184,92,.22) !important;
  color: #b9ad98 !important;
  font-family: "Space Grotesk","Helvetica Neue",Helvetica,Arial,sans-serif !important;
  font-size: 13.5px !important;
  line-height: 1.8 !important;
}

#outer #main li.blurb > ul.tags > li:not(:last-child):after {
  content: none !important;
}

#outer #main li.blurb > ul.tags > li + li:before {
  content: "◆" !important;
  display: inline-block !important;
  margin: 0 9px !important;
  color: #9a7a3c !important;
  font-family: "Space Grotesk","Helvetica Neue",Helvetica,Arial,sans-serif !important;
  font-weight: 400 !important;
  font-size: 7px !important;
  line-height: 1 !important;
  vertical-align: 2px !important;
}

#outer #main li.blurb > ul.tags > li a,
#outer #main li.blurb > ul.tags > li a.tag {
  color: #b9ad98 !important;
}

#outer #main li.blurb > ul.tags > li.warnings a,
#outer #main li.blurb > ul.tags > li.warnings a.tag {
  font-weight: 700 !important;
  color: #ff4a33 !important;
}

#outer #main li.blurb > ul.tags > li.relationships a,
#outer #main li.blurb > ul.tags > li.relationships a.tag {
  font-weight: 700 !important;
  color: #efe4d0 !important;
}

#outer #main li.blurb > ul.tags > li.characters a,
#outer #main li.blurb > ul.tags > li.characters a.tag {
  color: #d8ccb6 !important;
}

#outer #main li.blurb > ul.tags > li a:hover,
#outer #main li.blurb > ul.tags > li a.tag:hover {
  color: #ff4a33 !important;
}

#outer #main li.blurb > blockquote.userstuff.summary,
#outer #main li.blurb > blockquote.summary {
  max-width: 38em !important;
  margin: 14px 0 0 !important;
  padding: 2px 0 2px 16px !important;
  border: none !important;
  border-left: 3px solid #e2331f !important;
  background: transparent !important;
}

#outer #main li.blurb > blockquote.userstuff.summary,
#outer #main li.blurb > blockquote.userstuff.summary p {
  color: #d8ccb6 !important;
  font-family: "Space Grotesk","Helvetica Neue",Helvetica,Arial,sans-serif !important;
  font-size: 15px !important;
  line-height: 1.55 !important;
}

#outer #main li.blurb > blockquote.userstuff.summary p:last-child {
  margin-bottom: 0 !important;
}

#outer #main li.blurb > ul.series {
  margin: 12px 0 0 !important;
  color: #9a7a3c !important;
  font-family: "JetBrains Mono","SF Mono",Menlo,Consolas,"Courier New",monospace !important;
  font-weight: 500 !important;
  font-size: 10px !important;
  line-height: 1.5 !important;
  letter-spacing: .12em !important;
  text-transform: uppercase !important;
}

#outer #main li.blurb > ul.series a {
  color: #e5b85c !important;
}

#outer #main li.blurb > ul.series strong {
  color: #efe4d0 !important;
}

#outer #main li.blurb > dl.stats,
#outer #main .index li.blurb > dl.stats {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: stretch !important;
  justify-content: flex-start !important;
  max-width: none !important;
  margin: 20px -24px 0 !important;
  padding: 0 !important;
  border: none !important;
  border-top: 1px solid rgba(229,184,92,.3) !important;
  background: transparent !important;
  overflow: hidden !important;
}

#outer #main li.blurb > dl.stats > dt,
#outer #main li.blurb > dl.stats > dt[class] {
  display: block !important;
  flex: 1 1 92px !important;
  box-sizing: border-box !important;
  min-width: 0 !important;
  min-height: 54px !important;
  float: none !important;

  margin: -1px 0 0 -1px !important;
  padding: 13px 6px 0 13px !important;
  border: none !important;
  border-left: 1px solid rgba(229,184,92,.18) !important;
  border-top: 1px solid rgba(229,184,92,.18) !important;
  color: #9a7a3c !important;
  font-family: "JetBrains Mono","SF Mono",Menlo,Consolas,"Courier New",monospace !important;
  font-weight: 500 !important;
  font-size: 8px !important;
  line-height: 1.3 !important;
  letter-spacing: .1em !important;
  text-transform: uppercase !important;
  word-wrap: break-word !important;
}

#outer #main li.blurb > dl.stats > dd,
#outer #main li.blurb > dl.stats > dd[class] {
  display: flex !important;
  justify-content: flex-end !important;
  align-items: flex-end !important;
  align-self: flex-end !important;
  flex: 0 0 0px !important;
  box-sizing: content-box !important;
  width: 0 !important;
  min-width: 0 !important;
  float: none !important;

  margin: 0 11px 0 -11px !important;
  padding: 0 0 12px !important;
  border: none !important;
  color: #e5b85c !important;
  font-family: Unbounded,"Arial Black","Helvetica Neue",Arial,sans-serif !important;
  font-weight: 700 !important;
  font-size: 13px !important;
  line-height: 1 !important;
  letter-spacing: 0 !important;
  white-space: nowrap !important;
}

#outer #main li.blurb > dl.stats > dd[class] a,
#outer #main li.blurb > dl.stats > dd[class] a:link,
#outer #main li.blurb > dl.stats > dd[class] a:visited,
#outer #main li.blurb > dl.stats > dd[class] span,
#outer #main li.blurb > dl.stats > dd[class] strong {
  margin: 0 !important;
  color: inherit !important;
  font-family: inherit !important;
  font-weight: inherit !important;
  font-size: inherit !important;
  letter-spacing: inherit !important;
}

#outer #main li.blurb > dl.stats > dd[class] a:hover {
  color: #ff4a33 !important;
}

#outer #main li.blurb > dl.stats > dd.kudos,
#outer #main li.blurb > dl.stats > dd.kudos a,
#outer #main li.blurb > dl.stats > dd.kudos a:link,
#outer #main li.blurb > dl.stats > dd.kudos a:visited {
  color: #ff4a33 !important;
}

#outer #main li.blurb > .user,
#outer #main li.blurb > .user.module,
#outer #main li.blurb > ul.actions,
#outer #main li.blurb > p.actions {
  max-width: none !important;
}

#outer #main .pagination > li:not(.previous):not(.next):not(.gap) > a,
#outer #main .pagination > li:not(.previous):not(.next):not(.gap) > a:link,
#outer #main .pagination > li:not(.previous):not(.next):not(.gap) > a:visited,
#outer #main .pagination > li:not(.previous):not(.next):not(.gap) > span.current,
#outer #main .pagination > li > span.current {
  position: relative !important;
  z-index: 0 !important;
  display: inline-flex !important;
  align-items: center !important;
  justify-content: center !important;
  box-sizing: border-box !important;
  width: 42px !important;
  min-width: 42px !important;
  height: 42px !important;
  margin: 0 !important;
  padding: 0 !important;
  border: 2px solid #e5b85c !important;
  border-radius: 50% !important;
  background-color: #1a1513 !important;
  background-image: radial-gradient(circle, #2a221d 0 58%, #1a1513 60%) !important;
  box-shadow: inset 0 0 0 3px #1a1513, inset 0 0 0 4px rgba(229,184,92,.45) !important;
  color: #efe4d0 !important;
  font-family: "JetBrains Mono","SF Mono",Menlo,Consolas,"Courier New",monospace !important;
  font-weight: 700 !important;
  font-size: 10.5px !important;
  line-height: 1 !important;
  letter-spacing: 0 !important;
  text-decoration: none !important;
}

#outer #main .pagination > li:not(.previous):not(.next):not(.gap) > a:before,
#outer #main .pagination > li > span.current:before {
  content: "" !important;
  display: block !important;
  position: absolute !important;
  z-index: -1 !important;
  top: 50% !important;
  left: 50% !important;
  width: 20px !important;
  height: 20px !important;
  margin: -10px 0 0 -10px !important;
  box-sizing: border-box !important;
  border: 1px solid rgba(229,184,92,.75) !important;
  background: #0c0b0b !important;
}

#outer #main .pagination > li > span.current {
  border-color: #e5b85c !important;
  background-color: #b3160f !important;
  background-image: radial-gradient(circle, #e2331f 0 58%, #b3160f 60%) !important;
  box-shadow: inset 0 0 0 3px #b3160f, inset 0 0 0 4px rgba(246,234,214,.6) !important;
  color: #fff2d6 !important;
}

#outer #main .pagination > li > span.current:before {
  border-color: rgba(246,234,214,.75) !important;
  background: #7a1209 !important;
}

#outer #main .pagination > li:not(.previous):not(.next):not(.gap) > a:hover,
#outer #main .pagination > li:not(.previous):not(.next):not(.gap) > a:focus {
  border-color: #ff4a33 !important;
  color: #ff4a33 !important;
}

#outer #main .pagination > li.previous > a,
#outer #main .pagination > li.previous > a:link,
#outer #main .pagination > li.previous > a:visited,
#outer #main .pagination > li.next > a,
#outer #main .pagination > li.next > a:link,
#outer #main .pagination > li.next > a:visited,
#outer #main .pagination > li.previous > span,
#outer #main .pagination > li.next > span {
  min-width: 0 !important;
  height: auto !important;
  padding: 4px 0 !important;
  border: none !important;
  background: transparent !important;
  color: #e5b85c !important;
  font-family: "JetBrains Mono","SF Mono",Menlo,Consolas,"Courier New",monospace !important;
  font-weight: 700 !important;
  font-size: 10px !important;
  line-height: 1 !important;
  letter-spacing: .16em !important;
  text-transform: uppercase !important;
}

#outer #main .pagination > li.previous > span,
#outer #main .pagination > li.next > span {
  color: #6f6250 !important;
}

#outer #main .pagination > li.previous > a:hover,
#outer #main .pagination > li.next > a:hover {
  color: #ff4a33 !important;
}

#outer #main .pagination > li.gap {
  color: #9a7a3c !important;
  font-family: "JetBrains Mono","SF Mono",Menlo,Consolas,"Courier New",monospace !important;
  font-weight: 700 !important;
  font-size: 12px !important;
  letter-spacing: .3em !important;
}

#outer #main #workskin:before {
  background-image: repeating-linear-gradient(0deg, rgba(229,184,92,.035) 0 1px, transparent 1px 3px), repeating-linear-gradient(90deg, rgba(229,184,92,.03) 0 1px, transparent 1px 3px), linear-gradient(135deg, transparent 14px, #151313 0), linear-gradient(315deg, transparent 14px, #151313 0), linear-gradient(#151313, #151313), linear-gradient(#151313, #151313) !important;
  background-position: 0 0, 0 0, top left, bottom right, top right, bottom left !important;
  background-size: auto, auto, 51% 51%, 51% 51%, 50% 50%, 50% 50% !important;
  background-repeat: repeat, repeat, no-repeat, no-repeat, no-repeat, no-repeat !important;
}

#outer #main #workskin #chapters > div.userstuff,
#outer #main #workskin #chapters > div.chapter > div.userstuff {

  padding: 24px 0 8px !important;
  border: none !important;
  background: transparent !important;
  box-shadow: none !important;
}

#outer #main div.chapter.draft,
#outer #main #chapters div.draft,
#outer #main #workskin div.chapter.draft {
  opacity: 1 !important;
  box-sizing: border-box !important;
  margin: 0 0 28px !important;
  padding: 16px 3% 22px !important;
  border: 1px dashed rgba(255,74,51,.75) !important;
  border-radius: 0 !important;
  background: rgba(226,51,31,.045) !important;
  background-image: none !important;
  box-shadow: none !important;
}

#outer #main .draft,
#outer #main .child,
#outer #main .unwrangled,
#outer #main .unreviewed {
  background-color: transparent !important;
}

#outer #main p.draft-chapter.notice,
#outer #main .draft > p.notice {
  margin: 0 0 14px !important;
  padding: 10px 14px !important;
  border: none !important;
  border-left: 3px solid #e2331f !important;
  background: rgba(226,51,31,.13) !important;
  color: #efe4d0 !important;
  font-family: "Space Grotesk","Helvetica Neue",Helvetica,Arial,sans-serif !important;
  font-size: 14px !important;
  line-height: 1.5 !important;
}

#outer #main p.draft-chapter.notice:before {
  content: "Draft" !important;
  display: inline-block !important;
  margin: 0 10px 0 0 !important;
  padding: 3px 6px 2px !important;
  background: #e2331f !important;
  color: #f6dfa8 !important;
  font-family: "JetBrains Mono","SF Mono",Menlo,Consolas,"Courier New",monospace !important;
  font-weight: 700 !important;
  font-size: 9px !important;
  line-height: 1.3 !important;
  letter-spacing: .16em !important;
  text-transform: uppercase !important;
  vertical-align: 1px !important;
}

#outer #main .draft ul.chapter.actions,
#outer #main .draft > ul.actions {
  justify-content: flex-start !important;
  margin: 0 0 20px !important;
  padding: 0 !important;
}

#outer #main .draft ul.chapter.actions li {
  margin: 0 10px 8px 0 !important;
}

#outer #main .draft ul.chapter.actions input[type="submit"],
#outer #main .draft ul.chapter.actions button,
#outer #main .draft ul.chapter.actions a,
#outer #main .draft ul.chapter.actions a:link,
#outer #main .draft ul.chapter.actions a:visited {
  display: inline-block !important;
  box-sizing: border-box !important;
  width: auto !important;
  height: auto !important;
  margin: 0 !important;

  padding: 9px 16px !important;
  border: 1px solid #e5b85c !important;
  border-radius: 0 !important;
  background: transparent !important;
  box-shadow: none !important;
  color: #e5b85c !important;
  font-family: "JetBrains Mono","SF Mono",Menlo,Consolas,"Courier New",monospace !important;
  font-weight: 700 !important;
  font-size: 11px !important;
  line-height: 1.3 !important;
  letter-spacing: .14em !important;
  text-decoration: none !important;
  text-transform: uppercase !important;
}

#outer #main .draft ul.chapter.actions input[type="submit"],
#outer #main .draft ul.chapter.actions button {
  border-color: #ff4a33 !important;
  background: #e2331f !important;
  color: #f6dfa8 !important;
}

#outer #main .draft ul.chapter.actions a:hover,
#outer #main .draft ul.chapter.actions a:focus {
  border-color: #ff4a33 !important;
  color: #ff4a33 !important;
}

#outer #main .draft ul.chapter.actions input[type="submit"]:hover,
#outer #main .draft ul.chapter.actions input[type="submit"]:focus,
#outer #main .draft ul.chapter.actions button:hover,
#outer #main .draft ul.chapter.actions button:focus {
  background: #ff4a33 !important;
  color: #1a1010 !important;
}

#outer #main li.comment div.icon,
#outer #main div.comment div.icon,
#outer #main .inbox div.icon,
#outer #main #feedback li.comment div.icon,
#outer #main #feedback div.comment div.icon,
#outer #main .primary.header p.icon,
#outer #main li.user.blurb .header div.icon,
#outer #main li.user.blurb .header p.icon,
#outer #main li.pseud.blurb .header div.icon,
#outer #main li.pseud.blurb .header p.icon {
  display: block !important;
  box-sizing: border-box !important;
  padding: 4px !important;
  border: 2px solid #e5b85c !important;
  border-radius: 50% !important;
  background: #0c0b0b !important;
  box-shadow: 0 0 0 5px #0c0b0b, 0 0 0 6px rgba(229,184,92,.5) !important;
  overflow: hidden !important;
}

#outer #main li.comment div.icon a,
#outer #main div.comment div.icon a,
#outer #main .inbox div.icon a,
#outer #main .primary.header p.icon a,
#outer #main li.user.blurb .header .icon a,
#outer #main li.pseud.blurb .header .icon a {
  display: flex !important;
  align-items: center !important;
  justify-content: center !important;
  box-sizing: border-box !important;
  width: 100% !important;
  height: 100% !important;
  margin: 0 !important;
  padding: 0 !important;
  border: none !important;
  border-radius: 50% !important;
  background: transparent !important;
  line-height: 0 !important;
  overflow: hidden !important;
}

#outer #main li.comment div.icon img,
#outer #main div.comment div.icon img,
#outer #main .inbox div.icon img,
#outer #main .splash div.latest.messages div.icon img,
#outer #main .primary.header p.icon img,
#outer #main li.user.blurb .header .icon img,
#outer #main li.pseud.blurb .header .icon img,
#outer #main li.collection.blurb .header .icon img,
#outer #main li.skin.blurb .header .icon img,
#outer #main .skins li.blurb .header .icon img,
#outer #main li.comment div.icon a img.icon,
#outer #main div.comment div.icon a img.icon,
#outer #main .inbox div.icon a img.icon,
#outer #main .primary.header p.icon a img.icon,
#outer #main li.user.blurb .header .icon a img.icon,
#outer #main li.pseud.blurb .header .icon a img.icon {
  display: block !important;
  position: static !important;
  top: auto !important;
  right: auto !important;
  bottom: auto !important;
  left: auto !important;
  float: none !important;
  flex: 0 0 auto !important;
  align-self: center !important;
  box-sizing: border-box !important;
  width: 100% !important;
  height: auto !important;
  min-width: 0 !important;
  min-height: 0 !important;
  max-width: none !important;
  max-height: none !important;
  margin: 0 !important;
  padding: 0 !important;
  border: none !important;
  border-radius: 50% !important;
  background: transparent !important;
  box-shadow: none !important;
}

#outer #main li.comment div.icon span.icon,
#outer #main div.comment div.icon span.icon,
#outer #main .inbox div.icon span.icon {
  float: none !important;
  position: static !important;
  width: 100% !important;
  height: 100% !important;
  margin: 0 !important;
  padding: 0 !important;
  border: none !important;
  border-radius: 50% !important;
  box-shadow: none !important;
}

#outer #main #workskin .userstuff hr,
#outer #main .userstuff hr {
  position: relative !important;
  display: block !important;
  overflow: visible !important;
  box-sizing: border-box !important;
  width: 300px !important;
  max-width: 80% !important;
  height: 24px !important;
  margin: 2.2em auto !important;
  padding: 0 !important;
  border: none !important;
  color: transparent !important;
  background-color: transparent !important;
  background-image: linear-gradient(90deg, transparent, #9a7a3c 16%, #9a7a3c 84%, transparent) !important;
  background-position: 0 50% !important;
  background-size: 100% 1px !important;
  background-repeat: no-repeat !important;
}

#outer #main #workskin .userstuff hr:before,
#outer #main .userstuff hr:before {
  content: "" !important;
  display: block !important;
  position: absolute !important;
  top: 50% !important;
  left: 50% !important;
  width: 13px !important;
  height: 13px !important;
  margin: -6.5px 0 0 -6.5px !important;
  background: #e2331f !important;
  transform: rotate(45deg) !important;
  box-shadow: 0 0 0 3px #141111, 0 0 0 4px #e5b85c !important;
}

#outer #main #workskin .userstuff hr:after,
#outer #main .userstuff hr:after {
  content: "" !important;
  display: block !important;
  position: absolute !important;
  top: 50% !important;
  left: 50% !important;
  width: 66px !important;
  height: 7px !important;
  margin: -3.5px 0 0 -33px !important;
  background-color: transparent !important;
  background-image: radial-gradient(circle, #e5b85c 0 2.4px, transparent 2.9px), radial-gradient(circle, #e5b85c 0 2.4px, transparent 2.9px) !important;
  background-position: 0 0, 100% 0 !important;
  background-size: 7px 7px, 7px 7px !important;
  background-repeat: no-repeat, no-repeat !important;
}

#outer #main > h3.heading,
#outer #main > .wrapper > h3.heading,
#outer #main > h4.heading,
#outer #main .dashboard h3.heading,
#outer #main .splash h3.heading,
#outer #main.home h3.heading {
  padding-bottom: 13px !important;
  border-bottom: none !important;
  background-color: transparent !important;
  background-image: linear-gradient(90deg, #b8862b, #f6dd9a 22%, #e5b85c 38%, #fff0c4 52%, #c9973a 70%, #e5b85c 86%, #9a7a3c) !important;
  background-position: 0 100% !important;
  background-size: 100% 3px !important;
  background-repeat: no-repeat !important;
}

#outer {
  background-image: none !important;
  background-color: transparent !important;
}

#outer #header,
#outer #header.region {
  flex: 1 1 190px !important;
  width: auto !important;
  min-width: 0 !important;
  min-height: 0 !important;
  position: relative !important;
  top: auto !important;
  align-self: stretch !important;
  flex-direction: row !important;
  flex-wrap: wrap !important;
  align-items: flex-start !important;
  align-content: flex-start !important;
  padding: 28px 32px 24px 18px !important;
  background-color: #e2331f !important;
  background-image: repeating-linear-gradient(45deg, rgba(229,184,92,.75) 0 1px, transparent 1px 8.0139px), repeating-linear-gradient(-45deg, rgba(229,184,92,.75) 0 1px, transparent 1px 8.0139px), linear-gradient(#0c0b0b, #0c0b0b) !important;

  background-position: right bottom, right bottom, right top !important;
  background-size: 14px 68px, 14px 68px, 14px 100% !important;
  background-repeat: repeat-y, repeat-y, no-repeat !important;
}

#outer #header h1.heading {
  flex: 0 0 auto !important;
  margin: 0 18px 0 0 !important;
}

#outer #header #greeting,
#outer #header #login {
  flex: 1 1 180px !important;
  min-width: 0 !important;

  z-index: auto !important;
}

#outer #header nav:not(#greeting),
#outer #header > ul.primary,
#outer #header h2.collections,
#outer #header .collections.heading,
#outer #header .donate,
#outer #header .banner,
#outer #header #admin-banner,
#outer #header .admin-banner {
  flex: 1 1 100% !important;
  min-width: 0 !important;
}

#outer #header h2.collections,
#outer #header .collections.heading,
#outer #header .donate,
#outer #header .banner,
#outer #header #admin-banner,
#outer #header .admin-banner {
  order: 2 !important;
}

#outer #header ul.primary {
  display: flex !important;
  flex-wrap: wrap !important;
  position: relative !important;
}

#outer #header ul.primary > li,
#outer #header ul.primary > li.dropdown {
  flex: 1 1 80px !important;
  min-width: 0 !important;
  position: static !important;
}

#outer #header ul.primary > li.search {
  flex: 1 1 100% !important;
}

#outer #header ul.primary > li.dropdown > a,
#outer #header .primary > li.dropdown > a {
  padding-right: 8px !important;
}

#outer #header ul.user,
#outer #header #greeting ul.user {
  position: relative !important;
}

#outer #header ul.user > li,
#outer #header ul.user > li.dropdown,
#outer #header li.dropdown {
  position: static !important;
}

#outer #header ul.primary > li.dropdown > .menu,
#outer #header ul.user > li.dropdown > .menu,
#outer #header #greeting li.dropdown > .menu,
#outer #header #small_login,
#outer #small_login {
  top: auto !important;
  left: 0 !important;
  right: auto !important;
  width: 100% !important;
  min-width: 14em !important;
  max-width: none !important;
  margin: 0 !important;
  z-index: 60 !important;
}

#outer #header ul.primary > li.dropdown > .menu {
  min-width: 16em !important;
}

#outer #inner,
#inner {
  flex: 999 1 0px !important;
  min-width: 72% !important;
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: flex-start !important;
  align-content: flex-start !important;
  column-gap: 24px !important;

  padding-left: 2.4% !important;
  padding-right: 3.4% !important;
}

#outer #inner > #main,
#outer #inner > #main.region,
#outer #inner > #main.dashboard {
  flex: 999 1 0px !important;
  min-width: 62% !important;
}

#outer #dashboard,
#outer #dashboard.own,
#outer #dashboard.region.own,
#outer #dashboard.module,
#outer #inner > #dashboard {
  float: none !important;
  flex: 1 1 14em !important;
  width: auto !important;
  min-width: 0 !important;
  margin-right: 0 !important;
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: flex-start !important;
  column-gap: 24px !important;
}

#outer #dashboard > * {
  flex: 1 1 100% !important;
  min-width: 0 !important;
}

#outer #dashboard > ul,
#outer #dashboard > ul.navigation,
#outer #dashboard > ul.actions,
#outer #dashboard > ul.navigation.actions {
  flex: 1 1 8em !important;
}

#outer #main.filtered,
#outer #inner > #main.filtered {
  flex-direction: row-reverse !important;
  column-gap: 4% !important;
}

#outer #main.filtered > .index,
#outer #main.filtered > ol.index,
#outer #main.filtered > ul.index {
  flex: 3 1 440px !important;
  order: 4 !important;
}

#outer #main.filtered > form.filters,
#outer #main.filtered > #work-filters,
#outer #main.filtered > #bookmark-filters {
  flex: 1 1 230px !important;
  order: 3 !important;
  width: auto !important;
  margin-left: 0 !important;
  top: auto !important;
  right: auto !important;
  left: auto !important;
}

#outer.filtering,
#outer.wrapper.filtering {
  right: auto !important;
  left: auto !important;
}

#outer:after {
  content: "" !important;
  display: block !important;
  order: 2 !important;
  flex: 1 1 190px !important;
  align-self: stretch !important;
  box-sizing: border-box !important;
  min-width: 0 !important;
  height: auto !important;
  margin: 0 !important;
  padding: 0 !important;
  clear: none !important;
  visibility: visible !important;
  background-color: #e2331f !important;
  background-image: repeating-linear-gradient(45deg, rgba(229,184,92,.75) 0 1px, transparent 1px 8.0139px), repeating-linear-gradient(-45deg, rgba(229,184,92,.75) 0 1px, transparent 1px 8.0139px), linear-gradient(#0c0b0b, #0c0b0b) !important;
  background-position: right top, right top, right top !important;
  background-size: 14px 68px, 14px 68px, 14px 100% !important;
  background-repeat: repeat-y, repeat-y, no-repeat !important;
}

#outer #footer,
#outer #footer.region,
#footer,
#footer.region {
  flex: 999 1 0px !important;
  min-width: 72% !important;
  order: 3 !important;
  padding: 26px 44px 60px 30px !important;
}

#outer #main > h2.heading:not(.landmark),
#outer #main > .wrapper > h2.heading:not(.landmark) {
  padding-right: 18% !important;
  overflow-wrap: break-word !important;
  word-break: normal !important;
  hyphens: auto !important;
}

#outer #main .splash > .favorite,
#outer #main .splash > .module.favorite,
#outer #main .splash > .latest,
#outer #main .splash > .latest.messages,
#outer #main .splash > .messages,
#outer #main .splash > .module.messages,
#outer #main .splash > .inbox,
#outer #main .splash > .unread {
  flex: 1 1 340px !important;
  width: auto !important;
  min-width: 0 !important;
}

#outer #main .splash > .random,
#outer #main .splash > .random.readings,
#outer #main .splash > .readings,
#outer #main .splash > .browse,
#outer #main .splash > .module.browse {
  flex: 1 1 100% !important;
  width: auto !important;
}

#outer #header #greeting ul.user > li > a,
#outer #header #login ul.user > li > a,
#outer #header #login p.user > a,
#outer #header #login a#login-dropdown,
#outer #header ul.user > li > a,
#outer #header ul.user > li button,
#outer #header ul.user > li form.button_to button {
  white-space: normal !important;
  height: auto !important;
  max-width: 100% !important;
  word-wrap: break-word !important;
  word-break: break-word !important;
}

#outer #header .menu a,
#outer #header ul.menu a {
  white-space: normal !important;
  height: auto !important;
  word-wrap: break-word !important;
}