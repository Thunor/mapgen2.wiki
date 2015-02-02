# MapGen2

This is slightly newer than MapGen1...

    public class NoisyEdges {
    static public var NOISY_LINE_TRADEOFF:Number = 0.5;  // low: jagged vedge; high: jagged dedge
    
    public var path0:Array = [];  // edge index -> Vector.<Point>
    public var path1:Array = [];  // edge index -> Vector.<Point>
    
    public function NoisyEdges() {
    }

****

Objective C:

	- (void)applicationDidFinishLaunching:(UIApplication *)application {    
	    // Override point for customization after app launch    
	    [window addSubview:viewController.view];
	    [window makeKeyAndVisible];
	}


	- (void)dealloc {
	    [viewController release];
	    [window release];
	    [super dealloc]
	}

