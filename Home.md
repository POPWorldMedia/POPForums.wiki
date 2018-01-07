_Note: All of the existing documentation is for v13, which was the last stable release on the "old" ASP.NET MVC platform. The next bits, v14, are based on ASP.NET Core, presumably set to release some time after ASP.NET Core v2.1 is released. Docs will follow._

POP Forums v13 is a forum app for ASP.NET MVC used as the core for several sites maintained by the author. It is not a science project, but a long-term commitment to great community.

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

## Update: 2/14/15

v13 has been released! The details:

* Completely revised UI uses Bootstrap, replaces separate mobile views.
* New Q&A style forums.
* Preview your posts for formatting.
* Social logins using OWIN 2.x.
* StructureMap replaces Ninject for dependency injection.
* Admins can permanently delete a topic.
* Facebook and Twitter links added to profiles.
* IP ban works on partial matches.
* Bug: Initial user creation didn't salt passwords ([Codeplex 131](http://popforums.codeplex.com/workitem/131))
* Bug: Replies not triggering reindex for topics (#4).
* Bug: LastReadService often called from Post action of ForumController without user, throws null ref (#1).
* Bug: Reply and quote buttons appear in posts even when the topic is closed (#8).
* Bug: When email verify is on, changing email does not set IsApproved to false (#10).
* Bug: Image controller throws when Googlebot sends a weird If-Modified-Since header (#13).
* Bug: Reply or new topic can be added to archived forum via direct POST outside of UI (#15).
* Bug: Multiple entries to last forum and topic view tables causing exception when reading values into dictionary (#17).
* Experimental: Support for multiple instances in Azure with shared Redis cache (not production ready).

POP Forums v13 for ASP.NET MVC 5 is available right now. Want to see it running in production? Check out [PointBuzz](http://pointbuzz.com/), a community for Cedar Point amusement park fans. The forum is skinned to the look of the site using Bootstrap CSS overrides.

Do you speak English and another language? We want to make POP Forums globally useful. Starting with v9.2, the app is easily localized. We have volunteers translating to Spanish, Dutch, Ukrainian, Taiwanese Mandarin and German, and we'd love help for additional languages. Drop Jeff an e-mail to jeff@popw.com for more information.

Found a bug? Add it to the issue tracker.