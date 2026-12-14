# Autofill Devtools

This addon provides some tools to assist developers with autofilling.

# Features

- Display detected field information.
- Support temporary creation of credit card and address records for testing.
- Support capturing screenshots of the inspected results.
- Support downloading the page for offline investigation.
- Support adding and editing field type tags as data tags for machine learning.
- Support pre-filling information on Bugzilla to file Autofill site compatibility issues.
- Support generating a Firefox mochitest to verify field detection results.

![](screenshot.png)

# Using the addon

Once installed, you should see an "Autofill" panel in the Developer Tools.


# Helping debug an Autofill issue

If Firefox doesn't fill a form correctly on a site, you can capture what
Firefox detected on the page and attach it to a bug report. This lets
developers reproduce the problem without needing access to your account or
the same site state.

Requires Firefox 135 or later.

## 1. Open the Autofill panel

1. Install the add-on:
   1. In Firefox, open the
      [latest `autofill-devtools.xpi`](https://github.com/mozilla-extensions/autofill-devtools/releases/latest/download/autofill-devtools.xpi)
      link. (It is also listed under **Assets** on the
      [Releases page](https://github.com/mozilla-extensions/autofill-devtools/releases).)
   2. When Firefox asks whether to add "autofill-devtools", click **Add**.
2. Open the page that has the form problem. If the form only appears after
   some steps (for example a checkout step), get to that state first.
3. Open Developer Tools (`F12`, or `Cmd+Option+I` on macOS) and select the
   **Autofill** tab (see the arrow below).

   ![Firefox Developer Tools tab bar with the Autofill tab highlighted](docs/devtools-autofill-tab.png)

## 2. Inspect and take a screenshot

1. Click **Click to Inspect** (see the arrow below). The panel lists every
   field Firefox found on the page, with the field type it detected.

   ![Autofill panel toolbar with an arrow pointing at the Click to Inspect button](docs/inspect-button.png)

2. Take one screenshot with your operating system's screenshot tool
   (`Cmd+Shift+4` on macOS, `Win+Shift+S` on Windows) that shows
   **both the web page with the form and the Autofill panel with the inspect
   result**. For example:

   ![Example screenshot showing a form page on the left and the Autofill panel with the inspect result on the right](docs/example-screenshot.png)

Check the screenshot before sharing it: it can show personal information
that was on the page or typed into the form.

## 3. Download the page

Click the **Download the Web Page** button (the download arrow icon, see the
arrow below). It saves `page-<host>.zip` to your download folder, containing a
copy of the page that developers can open offline.

![Autofill panel toolbar with an arrow pointing at the Download the Web Page button](docs/download-button.png)

The copy can include personal information that was on the page or typed into
the form. Use an empty form or a logged-out session, and don't share it if you
have any concerns.

## 4. Report it

File a bug on [Bugzilla](https://bugzilla.mozilla.org/) under
**Toolkit :: Form Autofill** and attach the screenshot and
`page-<host>.zip`. Include:

- The URL of the page and the steps to reach the form.
- Your Firefox version (`about:support`).
- What you expected to be filled, and what happened instead.
