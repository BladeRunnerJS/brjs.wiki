Although the object-oriented model within BladeRunnerJS has been hugely beneficial compared to what we had in BladeRunner, it is, by default, detrimental to performance since the same operations are performed time and time again, requiring expensive disk I/O to be repeated unnecessarily. If each class were to memoize the computed values they were responsible for creating, then the performance would be significantly better than what we had in BladeRunner, since disk I/O would only limited to cases where the underlying files had actually changed.

Unfortunately there are a number of reasons why doing this is problematic:

  1. Memoization breaks encapsulation since it requires each class to understand the workings of dependent classes (specifically the files that will be read), both immediate and transitive. 
  2. There's no easy way to detect caching bugs caused by memoization, and since encapsulation has been broken then bugs will be common place.
  3. Any Caching bugs will severely damage our reputation since they are hard for developers to track down, and make the development environment unusable since the server will need to be restarted after every file change.

For memoization to work, we therefore need a solution that either doesn't break encapsulation or removes the harm associated with breaking encapsulation, and doesn't require additional testing. The solution I am proposing is to have each class that needs to memoize have an API that allows it to control what files can be read while the new result is being computed, so that an exception is thrown if a file is read outside of the permitted directories and files of all of the classes currently memoizing. Although this approach still breaks encapsulation since classes make assumptions about the directories that will be read from by other classes, developers will immediately be informed when their suppositions were incorrect.

To be absolutely sure that we are able to limit all APIs that read from the disk, a Java `SecurityManager` object will be installed that can universally vet all file-system access, regardless of the API responsible for it. Because there is a performance implication to installing a _security-manager_, installation will be optional within the model, and may only be done when running our unit and spec tests.

Here is an example of a unit test that chooses to enable file checking:

	@Before
	public void setup() {
		brjs.io().installFileAccessChecker();
	}

	@After
	public void tearDown() {
		brjs.io().uninstallFileAccessChecker();
	}

And here is what memoizing model/plug-in code will look like:

	private final File dir1 = new File("dir1");
	private final File dir2 = new File("dir2");
	
	private Foo foo;
	private final MemoizationGuard fooGuard = brjs.io().createMemoizationGuard(dir1, dir2);
	private Bar bar;
	private final MemoizationGuard barGuard = brjs.io().createMemoizationGuard(dir1, dir2);

	public Foo getFoo() {
		if(fooGuard.requiresMemoization()) {
			try(fooGuard.memoize()) {
				foo = createNewFoo();
			}
		}
	
		return foo;
	}

	public Bar getBar() {
		if(barGuard.requiresMemoization()) {
			try(barGuard.memoize()) {
				bar = createNewBar();
			}
		}
	
		return bar;
	}

Notice how we are making use of Java 7's _try-with-resources_ feature so we don't need to remember to signal the end of the memoization block, and don't need to worry about any exceptions that might be thrown.

The `BRJS.getFileIterator()` convenience method will also be made available via `BRJS.io()`, but will be re-implemented on top of the `createMemoizationGuard()` method, so we will end up with:

	brjs.io().getFileIterator(dir1);
