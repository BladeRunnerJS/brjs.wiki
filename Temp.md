```js
var component = require('component-util');

describe('counter', function() {
	it('displays the start index within a button', function() {
		let counter = component(<counter index=10/>);
		expect(counter.render()).toEqual(<button>10</button>);
	});

	it('updates the counter when clicked', function() {
		let counter = component(<counter index=10/>);
		counter.render().onClick();
		expect(counter).toEqual(component(<counter index=11/>));
	});
});
```

```js
var component = require('component-util');

describe('list', function() {
	it('shows the selected item from the list', function() {
		let list = component(<list-selector items=['one', 'two'], selected='two'>);
		expect(counter.render()).toEqual(
			<select>
				<option value='one'>
				<option value='two' selected>
			</select>
		);
	});

	it('updates the selected item when an item from the list is clicked', function() {
		let list = component(<list-selector items=['one', 'two'], selected='two'>);
		list.render().query('option:first-child').onClick();
		expect(counter).toEqual(component(<list-selector items=['one', 'two'], selected='one'>));
	});
});
```

```js
var component = require('component-util');

describe('auto-counter', function() {
	it('renders the counter starting at zero', function() {
		expect(component(<auto-counter/>).render()).toEqual(<span>1</span>);
	});

	it('displays the updated counter', function() {
		expect(component(<auto-counter/>, {count:10}).render()).toEqual(<span>10</span>);
	});
});
```

---

React Testing Primitives:

  1. `render(C) -> RR` (provided by [react-addons-test-utils](https://www.npmjs.com/package/react-addons-test-utils))
  2. `shallowRender(C) -> SRR` (provided by [react-addons-test-utils](https://www.npmjs.com/package/react-addons-test-utils))
  3. `create(SRR) -> C`
  4. `diff(C1, C2)`
  5. `diff(RR1, RR2)` (provided by [unexpected-react-shallow](https://www.npmjs.com/package/unexpected-react-shallow))
  6. `diff(SRR1, SRR2)` (provided by [unexpected-react-shallow](https://www.npmjs.com/package/unexpected-react-shallow))
  7. `find(C, selector) -> C` (provided by [teaspoon](https://www.npmjs.com/package/teaspoon))
  8. `find(RR, selector) -> RR` (provided by [rquery](https://github.com/percyhanna/rquery))
  9. `find(SRR, selector) -> SRR` (provided by [rquery](https://github.com/percyhanna/rquery))
