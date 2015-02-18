Standalone setup runs Cedar without any underlying test framework (SenTestingKit or XCTest). In this scenario, rather than having bundles of tests which are executed against your application, you create a standalone application which runs your tests. This has two main advantages: 
1. Your real application is never run under test, which avoids problems where the execution of real application affects the outcome of the tests.
1. Cedar reports more clearly when tests are skipped or pending.

Because the tests themselves are a separate application, you also need to add any code you are testing from your application, to the test application as well.

## Getting set up
* For iOS:
	1. Start by creating a new single view application to host your tests, we'll call this your Spec App.
	1. Add cedar as a dependency to this application, similar to how it is added to a test bundle on the [[Installation]] page.
	1. Remove the `AppDelegate`, `ViewController`, `Main.storyboard` files.
	1. Edit the target settings for 'Spec App':
	    1. Under 'General', clear the setting for 'Main Interface'
	1. Edit the `main.m` file in your Spec App, and change it to the following:
	    ```objective-c
		#import <UIKit/UIKit.h>
		#import <Cedar/Cedar.h>

		int main(int argc, char * argv[]) {
		    @autoreleasepool {
		        return UIApplicationMain(argc, argv, nil, @"CedarApplicationDelegate");
		    }
		}
		```

* For OS X:
	1. Start by creating a new command line tool to host your tests, we'll call this your Spec App.
	1. Add cedar as a dependency to this application, similar to how it is added to a test bundle on the [[Installation]] page.
	1. Edit the `main.m` file in your Spec App, and change it to the following:
		```
		#import <Cedar/Cedar.h>

		int main (int argc, const char *argv[]) {
		    return CDRRunSpecs();
		}
		```
		
## Adding and running specs

1. Add code from your application that you want test to your Spec App.
1. Add Cedar specs to your Spec App.
1. Select your Spec App target and run it with <kbd>⌘</kbd> + <kbd>R</kbd> to execute your tests.