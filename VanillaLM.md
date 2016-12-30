VanillaLM - an extension to HTML5 learning modules
==================

VanillaLM is an alternative to TinCanAPI or experienceAPI or xAPI (which is in fact all the same). Since TinCan needs a full REST-server for JSON and XML documents, an OAuth 1.0 implementation and a whole lot of conventions, we tried a different approach. Despite the guys that invented TinCan we want to exclude all learning modules that are no HTML learning modules. By doing that we can exchange the OAuth and the REST interface with the simple [Message-API in javascript](https://developer.mozilla.org/en-US/docs/Web/API/Window/postMessage). Also we need fewer conventions. And of course we leave XML out of our business, because noone wants that. Also we provide a small js-library that makes the job even easier for you to integrate VanillaLM into your HTML learning modules. At the end you will be surprised how convenient it can be to program some learning modules and even LMS-integration.

## What kind of Vanilla is this?

The name VanillaLM stands for Vanilla Learning Modules and is borrowed from the awesome javascript-framework [VanillaJS](http://vanilla-js.com/). Vanilla means that there is nothing really special about it. In VanillaJS this means you can do everything you want to do just with pure javascript without any added library.

In VanillaLM this means you can do anything you want to do for creating a learning module just with pure HTML5, CSS and javascript. These three technologies are most likely used when people talk about learning modules, which are in fact just a ZIP-file with some HTML pages in it. But when you talk about SCORM 1.2, SCORM 2014, TinCan, H5P and so on and so on you usually get a huge new technology stack including a REST-server, OAuth 1.0, XML documents, JSON-API and maybe even more.

Vanilla learning modules are just HTML learning modules. Each and every HTML learning module is a VanillaLM and each and every VanillaLM is a HTML learning module. This means both are almost the same.

## That's it? Just HTML? What is new about it?

VanillaLM adds some conventions to your HTML learning module. These conventions are not mandatory, but they help the LMS track what the user is doing in the HTML learning module. In a pure HTML learning module an LMS cannot see how many *points* the users achieved or what their learning state actually is. In TinCan-API the learning module uses OAuth to act in behalf of the user. So the learning module needs to implement OAuth and the LMS itself needs to be an OAuth provider. Also the LMS needs to be a REST-server that can be adressed by the learning module with OAuth.

In VanillaLM we use the [messaging api from javascript](https://developer.mozilla.org/en-US/docs/Web/API/Window/postMessage) for that. We define the convention that the LMS must cast the learning module either by

* opening it as a pop-up
* opening it in an iframe (may it be with the sandbox attribute or not)
* opening it through a link with `target="_blank"`.

Through these three cases the learning module knows what site has called the learning module (by the js object window.opener). And so the learning module can user the messaging api to post messages to the LMS. Again I should mention that this calling of the messaging API is not mandatory for the learning module. If it simply does not post messages, nothing bad will happen. The learning module itself would still be usable by the user.

## The message

The VanillaLM uses window.postMessage to transport messaged to the LMS. These messages are JSON objects in string representation like this:

    var opener = window.opener || window.parent;
    opener.postMessage(JSON.stringify({
        "vanillalm_secret": "7c4f4009154f9517fe438afeb146a8a8",
        "success": 1,
        "properties": {
            "Current page": "Page 3",
            "Has seen the dog": "yes"
        },
        "points": {
            "Winning points": 3,
            "Social score": 5
        }
    }, "*"));

Now let's discuss the parts of the message:

* **vanillalm_secret**: This parameter can be used by the LMS to check if incoming messages are exactly coming from the learning module the LMS is expecting. This is probably not needed but in some cases it might be a crutial security issue not to rely on such a secret parameter. The workflow is simple: The LMS appends the parameter `&vanillalm_secret=a07535cf2f8a72df33c12ddfa4b53dde` to the URL of the learning module. This learning module then recognizes this special parameter and saves it to the sessionStorage in javascript. Whenever it wants to post a message back to the LMS it passes the parameter back to the LMS like in the message above. The LMS then recognizes the parameter and checks it against the unique value it has once appended to the URL. If it does not match, the posted message will be rejected.
* **success**: May be 1 if the user succeeded the learning module or 0 if not. To succeed does not mean that the user has finished everything perfectly. It just means the user can apply to the next learning module if there is any. It's like a 4.0 in german class systems or an E note in english classes. It's probably not good, but the user passes the module anyway.
* **properties**: This is a dictionairy-value with the name of the property as the index and the value as ... ahem ... the value. The module can define any properties it wants. They might be an indicator for how far within the module the user has reached (like page 3) or some kind of medals or any other achievements.
* **points**: Points are just like properties in a way, with the only special restriction that their values must be numerical values that can be placed in a diagram. Points can have any name you want.

If you wonder about the `"*"` in the call above: it means the message should be posted to *opener* regardless of the domain of the opener. Learning modules are meant to be reused and should work in any environment so on domain x.myserver.com or in y.yourserver.com. So it is a good guess to leave that to "*", just like we did in our example.

## That's all?

Yes, that is all. `postMessage` is everything we need to keep track of the user during the attending of the learning module. As you can see our API is very small and intuitive and easy to implement for both the LMS and the module programmer. In comparison to TinCan we have the following differences:

* +: Every HTML learning module is a VanillaLM module.
* +: Every VanillaLM is a valid HTML learning module and can be exported to any LMS that are only supporting HTML modules but are not listening to the tracking messages.
* +: In TinCan the actors (our users) are identified by at least an email adress. For some people this might be a privacy issue, because email adresses are quite private attributes. VanillaLM won't ask for any email adress or any other special identifier. So if you are concerning about privacy and not in every case trusting the owner of the learning module TinCan might not be a good choice for you. VanillaLM is respecting your users' privacy even if the module is hosted on other systems. Privacy by design.
* -: VanillaLM modules are restricted to be HTML. TinCan has a wider range of usage scenarios. But as we all know almost all elearning modules are ZIP-packaged HTML documents. So even though this must count as negative, we would say that VanillaLM is only concentrating on the main scenario and wants to do that just right.

## The VanillaLM library

As you have seen above using the message API to send information to the LMS is not very complicated. But we thought, we could even provide some more convenience to the programmers of learning modules and created a javascript library that you can easily include into your learning module. With the library you can rewrite the above statement to this snippet:

    VanillaLM.markSuccess();
    VanillaLM.setAttribute("Current page", "Page 3");
    VanillaLM.setAttribute("Has seen the dog", "yes");
    VanillaLM.addPoints("Winning points", 3);
    VanillaLM.addPoints("Social score", 5);
    VanillaLM.send();

This is not only smaller and better speaking, but includes also some nice convenience-features:

* You don't need to care about the `vanillalm_secret` parameter. You don't even need to know about it or mention it or save it in sessionStorage. The library does that whole job for you.
* Everything that you send to the LMS will also be stored to the sessionStorage of the learning module. That means if you have three pages in your learning module and on page 3 you want to know how many *Winning points* the actor has got during page 1 and page 2 combined, you can just call `VanillaLM.getPoints("Winning points")` to fetch that information from sessionStorage. So the library is also a nice API for you to wrap the sessionStorage.

