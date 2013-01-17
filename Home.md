## Cedar, BDD style testing for Objective-C

Cedar is a self-contained behavior driven development (BDD) framework for Objective-C.  It provides improvements in clarity and better organizational facilities than the tools provided by OCUnit.  It comes with built-in matchers, test doubles and fakes.

```objective-c
describe(@"Cedar", ^{
	it(@"is great for testing Objective-C code", ^{
		yourTests should be_clearer();
	});
});
```
		
## What's here:

* [[Installation]]
* [[Getting Started]]
* [[Writing Specs]]
* [[Configuration]]
* [[Contributor Guide]]
* [[Troubleshooting]]
* [[Third Party Tools]]

## Maintainers
* [Adam Milligan](mailto:adam@pivotallabs.com) ([amilligan](http://github.com/amilligan)), Pivotal Labs
* [Sam Coward](mailto:scoward@pivotallabs.com) ([idoru](http://github.com/idoru)), Pivotal Labs
* [Dmitriy Kalinin](mailto:dmitriy@pivotallabs.com) ([cppforlife](http://github.com/cppforlife)), Pivotal Labs
* [John Barker](mailto:jbarker@pivotallabs.com) ([excepttheweasel](http://github.com/excepttheweasel)), Pivotal Labs


## Support

__Discussion:__ [Google Group](http://groups.google.com/group/cedar-discuss)<br/>
__Group email:__ [cedar-discuss@googlegroups.com](mailto:cedar-discuss@googlegroups.com)<br/>
__Current Build Status:__ [Cedar at Pivotal Labs CI](http://ci.pivotallabs.com)<br/>
__Report bugs__ at [GitHub](http://github.com/pivotal/cedar/issues)<br/>
__Project Backlog:__ [Cedar on Pivotal Tracker](http://www.pivotaltracker.com/projects/77775)<br/>
__Twitter:__ <img src="http://twitter-badges.s3.amazonaws.com/t_mini-c.png" alt=""/>[@cedarbdd](http://twitter.com/cedarbdd)<br/>  

-----