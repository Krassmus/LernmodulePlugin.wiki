VanillaLM - an extension to HTML5 learning modules
==================

VanillaLM is an alternative to TinCanAPI or experienceAPI or xAPI (which is in fact all the same). Since TinCan needs a full REST-server for JSON and XML documents, an OAuth 1.0 implementation and a whole lot of conventions, we tried a different approach. Despite the guys that invented TinCan we want to focus on pure HTML learning modules. By doing that we can exchange the OAuth and the REST interface with the simple [Message-API in javascript](https://developer.mozilla.org/en-US/docs/Web/API/Window/postMessage). Also we need fewer conventions. And of course we leave XML out of our business, because noone wants that. Also we provide a small js-library that makes the job even easier for you to integrate VanillaLM into your HTML learning modules. At the end you will be surprised how convenient it can be to program some learning modules and even LMS-integration.

## What kind of Vanilla is this?

The name VanillaLM stands for Vanilla Learning Modules and is borrowed from the awesome javascript-framework [VanillaJS](http://vanilla-js.com/). Vanilla means that there is nothing really special about it. In VanillaJS this means you can do everything you want to do just with pure javascript without any added library.

In VanillaLM this means you can do anything you want to do for creating a learning module just with pure HTML5, CSS and javascript. These three technologies are most likely used when people talk about learning modules, which are in fact just a ZIP-file with some HTML pages in it. But when you talk about SCORM 1.2, SCORM 2014, TinCan, H5P and so on and so on you usually get a huge new technology stack including a REST-server, OAuth 1.0, XML documents, JSON-API and maybe even more. You also need some database-tables that may or may not fit into your LMS structure and some ways for the learning module to fetch data from that database. In H5P you also need to implement a whole library-repository with administrators to accept user-uploaded libraries for their LMS. (How should these admins even know if those libraries are malware or useful?) At the end it's all very complicated.

Vanilla learning modules are just HTML learning modules. Each and every HTML learning module is a VanillaLM and each and every VanillaLM is a HTML learning module. This means both are almost the same. If you can write a website you can write a VanillaLM module.

## That's it? Just HTML? What is new about it?

VanillaLM adds some conventions to your HTML learning module. These conventions are not mandatory, but they help the LMS track what the user is doing in the HTML learning module. In a pure HTML learning module an LMS cannot see how many *points* the users achieved or what their learning state actually is. In TinCan-API the learning module uses OAuth to act in behalf of the user. So the learning module needs to implement OAuth and the LMS itself needs to be an OAuth provider. Also the LMS needs to be a REST-server that can be adressed by the learning module with OAuth.

In VanillaLM we use the [messaging api from javascript](https://developer.mozilla.org/en-US/docs/Web/API/Window/postMessage) for that. We define the convention that the LMS must cast the learning module either by

* opening it in an iframe (recommended with the sandbox attribute)
* opening it through a link with `target="_blank"` (but this is not recommended due to a [security issue](https://www.jitbit.com/alexblog/256-targetblank---the-most-underestimated-vulnerability-ever/)).
* opening it as a pop-up (also not recommended)

Through these three cases the learning module knows what site has called the learning module (by the js object window.opener). And so the learning module can use the messaging api to post messages to the LMS. Again I should mention that this calling of the messaging API is not mandatory for the learning module. If it simply does not post messages, nothing bad will happen. The learning module itself would still be usable by the user.

## The message

The VanillaLM uses window.postMessage to transport messaged to the LMS. These messages are JSON objects in string representation like this:

    var opener = window.opener || window.parent;
    opener.postMessage(JSON.stringify({
        "secret": "7c4f4009154f9517fe438afeb146a8a8",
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

* **secret**: This parameter can be used by the LMS to check if incoming messages are exactly coming from the learning module the LMS is expecting. This is probably not needed but in some cases it might be a crutial security issue not to rely on such a secret parameter. The workflow is simple: The LMS appends the GET parameter `&vanillalm_secret=a07535cf2f8a72df33c12ddfa4b53dde` to the URL of the learning module. This learning module then recognizes this special parameter and saves it to the sessionStorage in javascript. Whenever it wants to post a message back to the LMS it passes the parameter back to the LMS like in the message above. The LMS then recognizes the parameter and checks it against the unique value it has once appended to the URL. If it does not match, the posted message will be rejected.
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

## Additional API

For some reasons you want more. MORE! Yes, this VanillaLM specification is not much until now. It is simply enough to get some small information about the user back to the LMS. But maybe you also want some real communication between the LMS and the learning module. And yes, we have that, too. Remember that all of these API methods are optional, so neither the learning module nor the LMS must implement them. So you should respect that each further API call could just be unanswered.

### Unified styling

Sometimes it is kind of awkward that the LMS and the learning module have such different look and feel. Maybe the font is different, maybe the learning module has a black background and the LMS a yellow one. Stuff like that is likely to happen. For this case the learning module could request a bunch of basic style attributes from the LMS. And this happens again via the `postMessage`-method.

    var opener = window.opener || window.parent;
    var request_id = Math.floor(Math.random() * 1000000); //just any random unique id
    opener.postMessage(JSON.stringify({
        "secret": "7c4f4009154f9517fe438afeb146a8a8",
        "request": "/style",
        "request_id": request_id
    }, "*"));

Now the LMS receives the request, can validate it by the `secret` parameter and the `request` parameter indicates the purpose of the request: The learning module wants styling-information. The LMS can then prepare a JSON string with the `secret`, the `request_id` (so that the module is able to tell which of possibly many requests that may be sent parallely is actually answered) and the styling information and send them back. All the while the learning module is awaiting the answer from the LMS like this:

    window.addEventListener("message", function (event) {
        var message = JSON.parse(event.data);
        if (message.secret === "7c4f4009154f9517fe438afeb146a8a8" 
                && message.request_id === request_id) {
            var style = document.getElementsByTagName("body")[0].style;
            style["color"] = message["color"];
            style["background-color"] = message["background-color"];
            style["font-family"] = message["font-family"];
        }
    }, false);

That code is not much, but it can still be wrapped in our VanillaLM-library like above. If you have VanillaLM.js included you can write

    VanillaLM.getStyle().then(function (style) {
        //set styles to CSS custom attributes (CSS variables):
        var style = document.getElementsByTagName("body")[0].style;
        style["color"] = message["color"];
        style["background-color"] = message["background-color"];
        style["font-family"] = message["font-family"];
    });

as a shortcut. But because our VanillaLM calls this method everytime it starts, you can even leave that javascript lines away. Yes, the VanillaLM.js takes care of the js-part. You can just rely on CSS custom variables and use them in your CSS of your learning module. Write that in your CSS file:

    body {
        font-family: var(--vanillalm-font-family);
        color: var(--vanillalm-color);
        background-color: var(--vanillalm-background-color);
    }

And you're done! Just with these few lines of CSS your learning module will look much more like the surrounding LMS (if the LMS is supporting this request for styling-information). We think it can't be any more convenient for a developer.

### Additional information about the actor

Up to this time the current actor is like an unknown person to the learning module. Maybe that's good for security reasons, maybe it's not so good because the learning module needs something to identify the actor or send him/her some emails about learning progress. Now the learning module can request information about the current actor just like it would request styling information. It's really the same just with the difference that the `request` parameter changes to `/actor/current` and of course the values the LMS is returning also change. We just show the VanillaLM.js notation:

    VanillaLM.getActor(function (actor) {
        var user_id = actor.id; //a unique identified of the actor (or null)
        var name = actor.name; //the full name of the actor (or null)
        var email = actor.email; //the email of the actor (or null)
        var avatar = actor.avatar; //a URL of an image of the actor (or null)
        var lms = actor.lms; //the name of the LMS (or null)
        var language = actor.language; //language tag as in RFC5646 like "en-US" or "de-DE"
        if (name) {
            alert("Your name is " + actor.name);
        } else {
            alert("Your name is not set by the LMS.");
        }
    });

Or alternatively `VanillaLM.getActor().then(function (actor) { ... });`. Please bear in mind that the LMS only returns information of the actor if it allows that. In some cases all actors will participate anonymously and that must be supported by your learning module as well. Maybe the name will be provided by the LMS but not the email, maybe only the user_id as a unique identifier. Maybe the user_id is also used within the LMS internally and maybe it is just unique for the use of the learning module and is not connected to any attributes of the LMS or the LDAP behind the LMS. The LMS decides all of this and the learning module should not rely on any of these information.

### Configuring the learning module

At some time one learning module should be instantiated in different contexts. That's the main idea behind learning modules since the SCORM-beginnings: reuse them! But sometimes you might want to edit just some small parts of the learning module. With VanillaLM you can let the LMS configure these parts and send their values directly to the learning module.

To achieve this the learning module should declare right at the beginning of being loaded that it is configurable.

    var opener = window.opener || window.parent;
    var request_id = Math.floor(Math.random() * 1000000); //just any random unique id
    opener.postMessage(JSON.stringify({
        "secret": "7c4f4009154f9517fe438afeb146a8a8",
        "request": "/configs",
        "request_id": request_id,
        "default_configs": {
            "Welcome message": "Hello folks!",
            "Winning points": 20
        }
    }), "*");

Or in VanillaLM.js ...

    VanillaLM.setDefaultConfigs({
        "Welcome message": "Hello folks!",
        "Winning points": 20
    });

In the first version you would receive another request from the LMS that is telling the learning module the modified configs like this.

    document.getElementById("lernmodule_iframe").contentWindow.postMessage(JSON.stringify({
        "secret": '<?= $framesecret ?>',
        "request_id": message.request_id,
        "configs": {
            "Welcome message": "Now as you solved the last learning module, we want to examine ...",
            "Winning points": 12
        }
    }), "*");

VanillaLM.js takes care of this return-statement from the LMS and saves the modified configs in a separate variable. You can then access these configs from the LMS with

    VanillaLM.getConfig("Winning points")

If the LMS didn't return anything the value of the config will still be the default value `20`. But if the LMS or the teacher within the LMS wants to change that value, he/she is free to do that.

### Inviting other actors (players)

Sometimes you don't want to attend a learning module alone. Maybe you need another friend to solve special tasks within the learning module, maybe you even want to play against your friend(s).

In VanillaLM you can request some invitations to the LMS. The LMS then is responsible to find some other persons to join you. That is done like that:

     VanillaLM.invite(max, { "vanillalm_game_id": "567857653bkjg26" }, function () {
          alert("Please wait until the other players arrive.");
     });

The request has a maximum number of players that are allowed that is described in the parameter `max`. The second parameter is an object of GET-parameters that should be appended to the URL of the learning module when a new actor/players arrives. The shown parameter `vanillalm_game_id` is a strong recommendation but not a must. But each game should have a game_id. Note that we call this a *game* even though it might be a serious learning module. Mathematicians name everything a game if more than one person takes part in it.

This is a rather small request. The magic really happens at two different sides.

1. The LMS accepted the request and returns the callback to the elearning module. This callback only tells the learning module that the LMS supports the request. It can now wait for new players to arrive. It is completely up to the LMS to gather the actors/players.
2. When a new player arrives he/she gets the URL with the appended parameters from parameter two of the function. The learning module should now anticipate something like this: "Wow, this user already has a `vanillalm_game_id` appended from the LMS, so I should connect him/her with all the other actors/players that are waiting."

No how can a learning module connect them players with each other? Well, for this case HTML5 is sadly not enough. The learning module has to manage that with at least some kind of servers. You could use [WebRTC](https://webrtc.org/) (it is known for video-conferencing but you can also use it for real time data channels, RTCDataChannel, to create interactive game scenarios) or establish a websocket-connection via a third-party-server (which can be in fact your own server). Whatever it is, connecting the actors/players is due to the learning module itself and not part of the VanillaLM spec.

When the game is started and no more players are accepted, the learning module can terminate all open invitations.

     VanillaLM.terminateInvitation("567857653bkjg26", function () {
          alert("Now we can start the game.");
     });

The first parameter of the method has to be exactly the `vanillalm_game_id` from above. This means that it is a very good practice to name the above parameter exactly `vanillalm_game_id` and not try another name. That makes the work of the LMS easier! The LMS will then recognize the `vanillalm_game_id` and cancel all open invitations and won't let any new players enter that game.

### Posting messages to the actor's timeline

The learning module might want to post something to the *timeline* of the user.

     VanillaLM.postTimelineMessage("Hey, I just achieved 2000 points in 'Learn about coding'.");

The LMS may filter spam-messages, other user's may disable messages from learning modules. And remember: some LMS even don't have a user-timeline.

## OpenGraph in VanillaLM

Learning modules are often uploaded or shared via a link. So you have either a ZIP file or a simple URL. If you want to resolve a name of the learning module, a description, maybe an image of even a describing video you can try the OpenGraph protocol to fetch all of these information. OpenGraph is a widely used protocol in the internet to provide exactly these information to a facebook timeline, twitter feed or some more websites in which only a rough URL is shared.

So it is a recommendation that the learning module should also support OpenGraph attributes so that everyone and maybe even the LMS knows what the name, description and maybe a describing image or logo of the module is.

See the brilliant OpenGraph-website: 

**[http://ogp.me/](http://ogp.me/)**

If the learning module is a ZIP file you should provide an index.html page and that page should contain some OpenGraph tags.

If you want to declare that your learning module is a VanillaLM compatible learning module add the OpenGraph tags

    <meta property="og:type" content="elearning">
    <meta property="og:type:elearning" content="vanillalm">

But this is not a must and especially an optional extension of the OpenGraph protocol.