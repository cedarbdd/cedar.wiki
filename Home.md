## Cedar, BDD style testing for Objective-C
[![Build Status](https://travis-ci.org/pivotal/cedar.png?branch=master)](https://travis-ci.org/pivotal/cedar)<br/>

Cedar is a self-contained behavior driven development (BDD) framework for Objective-C.  It provides improvements in clarity and better organizational facilities than the tools provided by OCUnit.  It comes with built-in matchers, test doubles and fakes.

```objective-c
describe(@"Cedar", ^{
	it(@"is great for testing Objective-C code", ^{
		yourTests should be_clearer();
	});
});
```

```swift
class CedarSpec: CDRSpec {
    override func declareBehaviors() {
        describe("Cedar") {
            it("also works great in Swift with a matcher framework like Nimble") {
                expect(CedarSpec.description()).to(equal("your favorite Swift BDD tool"))
            }
        }
    }
}
```
		
## What's here:

* [[Installation]]
* [[Getting Started]]
* [[Writing Specs]]
* [[Configuration]]
* [[Contributor Guide]]
* [[Troubleshooting]]
* [[Third Party Tools & Code]]


## Support

__Discussion:__ [Google Group](http://groups.google.com/group/cedar-discuss)<br/>
__Group email:__ [cedar-discuss@googlegroups.com](mailto:cedar-discuss@googlegroups.com)<br/>
__Report bugs__ at [GitHub](http://github.com/pivotal/cedar/issues)<br/>
__Project Backlog:__ [Cedar on Pivotal Tracker](http://www.pivotaltracker.com/projects/77775)<br/>
__Twitter:__ <img src="http://twitter-badges.s3.amazonaws.com/t_mini-c.png" alt=""/>[@cedarbdd](http://twitter.com/cedarbdd)<br/>  

-----