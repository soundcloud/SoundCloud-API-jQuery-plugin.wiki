<h2 id="t-o-c">Table of contents</h2>
* [Introduction](#introduction)
* [Consumer key](#api-key)
* [Quick start](#quick-start)
* [Settings](#settings)
* [Events](#events)
* [Methods](#methods)
* [Licensing](#licensing)

<a name="introduction"></a>
<h2 id="introduction">Introduction</h2>
This plugin allows you to integrate the SoundCloud data in your JavaScript based web apps in an easy an convenient way. It's been enabled by oAuth2 authentication framework, you can read more about it here an in the SoundCloud API docs. The API plugin automates the authorization flow, gives you the methods to write and read data to and from SoundCloud, and signals it's progress using jQuery custom plugins.

Before you'll start experimenting, you have to know that only modern browsers are supported:
Firefox 3+, Safari 3+, Google Chrome, Opera 10, Internet Explorer 8.

Please keep in mind, that for the security reasons the authorization won't be permanent. The authorization token will be valid for one hour. After that you'll need to authorize the app again.

<a name="api-key"></a>
<h2 id="api-key">Consumer key</h2>
First and most important, you'll need to get a Consumer Key from SoundCloud. If you haven't got one already, just register an app on the [[SoundCloud Apps|http://soundcloud.com/you/apps/new]] page.

<a name="quick-start"></a>
<h2 id="quick-start">Quick start</h2>
Copy the jquery.sc.api.js to your app and add it to your HTML code (preferably at the end of the `body` tag)
    <script type="text/javascript" charset="utf-8" src="scripts/jquery.sc.api.js"></script>
then, just add this line it in the external or inline script:
    var api = $.sc.api(put your Consumer key here);

Now, if you reload your page in the browser, you should see an 'Authorize' link at the top of the page. (If you don't, check if the path to the plugin file is correct and the Consumer key is right).

If you click on the 'Authorize' link, you'll be taken to SoundCloud Connect page, where you'll have to confirm the app, so it can access your SoundCloud account. After successful confirmation you'll be redirected back to your page, and you'll see your username at the top of the page.

That's it, you have successfully connected to SoundCloud API via oAuth2.

<a name="settings"></a>
<h2 id="settings">Settings</h2>
There are certain default methods and settings that you can override while initializing the API wrapper. You can pass these settings as argument to the main plugin method.
Example:
    var api = $.sc.api(put your Consumer key here, {
      useSandbox: true,
      container: $('#my-login-container'),
      onNonAuth: function(connectUrl, container){
        alert('please authorize at ' +  connectUrl + '!');
      },
      onAuthSuccess: function(user, container){
        $('#my-login-container').text('You are ' + user.username + ' on SoundCloud!');
      }
    });

**debug** *Boolean* (default: true)

if enabled, it will print most of errors into your browser's console.


**useSandbox** *Boolean* (default: false)

if enabled, will use the sandbox-soundcloud.com instead of the main soundcloud.com. set it to true, if you're still working on your code, revert to false for the live deploy.


**redirect** *String* (default: window.location.href.replace(/(\?|#).*$/, ''))

redirect after authorization, default is your current page url(with all parameters and hash fragments stripped)


**container** *DOMNode/jQuery* Object (default: $('#sc-container'))

the DOM node where the authorization link and status is displayed


**authRequired** *Boolean* (default: true)

you can disable the authorization flow altogether if you plan to only read the public resources using the wrapper [[methods|#methods]].


**reAuthorize** *Boolean* (default: true)

if enabled, it will try to automatically re-authorize on expired token

**onNonAuth** *Function* (args: connectUrl, container)

called when no valid token is found, here you can prompt the user to authorize your app. per default it will generate a link to authorization page in the container.


**onAuthSuccess** *Function* (args: user, container) { 

called when valid token is detected, per default it will generate a login text with a username in the container.


**onAuthDeny** *Function* (args: error)

called when user denied the authorization, e.g. you can show a warning or notice then


**onApiError** *Function* (args: error)

called when the wrapper gets an error from the SoundCloud API, e.g. when your token has expired, etc.

<a name="events"></a>
<h2 id="events">Events</h2>
Custom events get triggered on most of the activity. The events dictionary is available as an object $.sc.api.events you can bind to them like this:

    $(document).bind($.sc.api.events.AuthSuccess, function(event) {
      var user = event.user;
      // call the api method
      api.get('/me/tracks', function(data) {
        console.log('and here are your tracks', data);
      });
    });

The following events are available:

* $.sc.api.events.AuthSuccess
* $.sc.api.events.AuthSuccess
* $.sc.api.events.AuthDenied
* $.sc.api.events.AuthError
* $.sc.api.events.NonAuth
* $.sc.api.events.ApiCall
* $.sc.api.events.ApiError
* $.sc.api.events.UnSupported


<a name="methods"></a>
<h2 id="methods">Methods</h2>
When you initialize the wrapper, it will return an object with a few available methods and properties.
Example:
    var api = $.sc.api(put your Consumer key here);
    // wait for the API to be available
    $(document).bind($.sc.api.events.AuthSuccess, function(event) {
      var user = event.user;
      // call the api method
      api.get('/me/tracks', function(data) {
        console.log('and here are your tracks', data);
      });
    });

**isAuthorized** *Boolean*
returns if the user has successfully authorized your app. Please keep in mind, that it doesn't guarantee that the token is still valid!

**supported** *Boolean*
returns false, if the browser isn't supported

**authorize** *Function*
will force the authorization immediately, useful e.g. when the SoundCloud API is required for certain features in your app. Please note: you should never force the user to authorize on the page load, please make sure they know why they should do it first!

**logout** *Function*
will destroy the authorization by removing the token reference

**get** *Function (args: resource, [data], callback)*
do a GET request to the API, on success it will execute the callback, with the returned data as first argument

**post** *Function (args: resource, [data], callback)*
do a POST request to the API, on success it will execute the callback, with the returned data as first argument

**put** *Function (args: resource, [data], callback)*
do a PUT request to the API, on success it will execute the callback, with the returned data as first argument

**delete** *Function (args: resource, [data], callback)*
do a DELETE request to the API, on success it will execute the callback, with the returned data as first argument

<a name="licensing"></a>
<h2 id="licensing">Licensing</h2>

The project is published under an MIT license:

Copyright (c) 2010 SoundCloud Ltd.

Permission is hereby granted, free of charge, to any person
obtaining a copy of this software and associated documentation
files (the "Software"), to deal in the Software without
restriction, including without limitation the rights to use,
copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the
Software is furnished to do so, subject to the following
conditions:

The above copyright notice and this permission notice shall be
included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND,
EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES
OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND
NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT
HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY,
WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING
FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR
OTHER DEALINGS IN THE SOFTWARE.
