```
describe('A database', ()=>{
	describe('has access rules', ()=>{
		xit('that grant read/write only to its owner, when created')
	})
})

describe('A table', ()=>{
	xit('must belong to one database')

	describe('has access rules', ()=>{
		xit('that are inherited from its parent database')
	})
})

describe('A section', ()=>{
	xit('must belong to one table')
	xit('has the same column widths as its sibling sections')
	xit('has many ordered rows')
	xit('may have its rows sorted according to the values in one column')
	xit('may have its rows sorted by a custom function')
	xit('has many ordered columns')

	describe('has access rules', ()=>{
		xit('that are inherited from its parent table')
	})
})

describe('A row', ()=>{
	xit('must belong to one section')

	describe('has access rules', ()=>{
		xit('that are inherited from its parent section')
	})
})

describe('A column', ()=>{
	xit('must belong to one section')
	xit('may be either a formula column or an input column')

	describe('has access rules', ()=>{
		xit('that are inherited from the corresponding column of its parent section')
	})
})

describe('A cell', ()=>{
	xit('must belong to one row')
})

```