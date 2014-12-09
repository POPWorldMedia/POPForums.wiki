_Note: If you're cloning the current source, there is a whole lot there that isn't in the v12 release. Use that at your own risk, but I'll get some documentation around it when it's closer to release._

POP Forums v12 is a forum app for ASP.NET MVC used as the core for several sites maintained by the author. It is not a science project, but a long-term commitment to great community.

_Thank you, CodePlex, for more than four great years, 8,000 downloads and 85,000 page views. You will be missed! (7/20/14)_

The project goals include are: 
* Use ASP.NET MVC, including a mobile interface.
* Make the project open source under Ms-PL.
* Be the best ASP.NET-based forum.
* Not duplicate UBB's 1998 UI for the Nth time.
* Localize: Now available in English, Spanish, German, Ukrainian, Dutch and Taiwanese Mandarin.

More information: 
* [[FAQ]]
* [[POP Forums Version History|Version-History]]
* [Live demo](http://popforums.com/Forums)
* Follow more on [Jeff's blog](http://jeffputz.com/)

Setup:

To set it up, check the installation instructions in the [[Documentation]] section. See also: [[The Scoring Game]].

Read the post on how to use the Scoring Game in your ASP.NET MVC app.

![](http://download-codeplex.sec.s-msft.com/Download?ProjectName=popforums&DownloadId=471683) ![](http://download-codeplex.sec.s-msft.com/Download?ProjectName=popforums&DownloadId=471685)

As seen on [CoasterBuzz](http://coasterbuzz.com/), a roller coaster enthusiast site:

![](http://download-codeplex.sec.s-msft.com/Download?ProjectName=popforums&DownloadId=471691) ![](http://download-codeplex.sec.s-msft.com/Download?ProjectName=popforums&DownloadId=471693)

## Update: 4/25/14

v12.1 has been released! The details:

* Added Taiwanese Mandarin translation
* Fixed HtmlHelper to remove reference to DependencyResolver. #122: HtmlHelper for role checkboxes referenced static DependencyResolver
* Disable submit buttons on new topics/replies for mobile views. #121: Port the submit button disable for posts in mobile view
* Fixed mobile view of edit doesn't parse text for overridden mobile mode. #123: Mobile post edit view has HTML, save doesn't persist line breaks

v12 has been released! Here's what's new:

* Updated to use .NET 4.5.1 and MVC 5, including the latest library code (jQuery, SignalR, OWIN, etc.)
* User passwords now include per-user salt, backward compatible to existing user data. #120: Salt passwords by user
* External logins implemented via OWIN, for Google, Facebook, Twitter and Microsoft accounts. #117:Integrate the OWIN external auth stuff
* YouTube URL's not formatted as hyperlinks converted to embedded video, provided images are allowed in posts. #116: Parse YouTube URL's to convert into YouTube iframes
* Controller dependencies converted to private members. #115: Refactor controller dependencies to private members

POP Forums v12 for ASP.NET MVC 5 is available right now. Want to see it running in production? Check out [CoasterBuzz](http://coasterbuzz.com/), a community for roller coaster enthusiasts. The forum is skinned to the look of the site, while the entire site uses the mobile view framework (with color changes to the skin).

Do you speak English and another language? We want to make POP Forums globally useful. Starting with v9.2, the app is easily localized. We have volunteers translating to Spanish, Dutch, Ukrainian, Taiwanese Mandarin and German, and we'd love help for additional languages. Drop Jeff an e-mail to jeff@popw.com for more information.

Found a bug? Add it to the issue tracker.