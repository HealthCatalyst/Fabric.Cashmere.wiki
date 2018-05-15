## Committee Purpose
_updated 5/3/2018_

Provide leadership and guidance in the development of Cashmere both from an engineering and design perspective.  The committee will set goals, guide development, establish standard practices, and be the final word on directional decisions.

## Committee Composition
_updated 5/3/2018_

The committee will be composed of seven members:
* Two members from Technology leadership
* One member from User Experience
* One developer representative from each of the four product lines

## Voting
_updated 5/3/2018_

Decisions always require a super majority vote (5 of 7).  Committee members may assign a proxy to vote for them if they are unable to attend a meeting

## Current Release
_updated 5/3/2018_

Cashmere is currently in an **alpha** release state.  We strongly encourage all development teams to begin using it even as alpha – but with the knowledge that there may be some bumps in the road.  However, there is nothing better to help the library mature than having teams start to use.  Especially if those teams submit issues as the run into problems, or even better, submit pull requests with fixes.  An official roadmap for future releases will be solidified by the steering committee very soon.

## Supported Technology
_updated 5/15/2018_

Cashmere is meant to support Angular web applications.  Angular is the framework used by Health Catalyst product development, and until that changes, Cashmere will be built for Angular.  Development teams should not be using other tech stacks and should not be building their own components using other frameworks based on Cashmere style.  To do so would undermine Cashmere’s ability to achieve its goals.

## Custom Components
_updated 5/15/2018_

The default for developers should be to use the components in Cashmere.  We don't want developers to give up on them before suggesting a simple PR that adds what they need, or taking a few more minutes longer to dive in and understand the docs.  Style sheets will be built instead of components in the case of: native DOM elements where are not going to add functionality, or for very complex components that have solid native DOM fallbacks (i.e. tables).  Associated style sheets will not be included as a standard for components outside of this because it encourages developers to grab the styles and build their own components.