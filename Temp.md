```js
var render = require('render-util');

describe('counter', function() {
	it('displays the start index within a button', function() {
		let counter = component(<counter index=10/>);
		expect(counter.render()).toEqual(<button>10</button>);
	});

	it('updates the counter when clicked', function() {
		let counter = component(<counter index=10/>);
		counter.render().onClick();
		expect(counter.render()).toEqual(<button>11</button>);
	});
});
```

```js
var render = require('render-util');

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
		expect(counter.render()).toEqual(
			<select>
				<option value='one' selected>
				<option value='two'>
			</select>
		);
	});
});
```

```js
var render = require('render-util');

describe('auto-counter', function() {
	it('renders the counter starting at zero', function() {
		expect(component(<auto-counter/>).render()).toEqual(<span>1</span>);
	});

	it('displays the updated counter', function() {
		expect(component(<auto-counter/>, {count:10}).render()).toEqual(<span>10</span>);
	});
});
```
