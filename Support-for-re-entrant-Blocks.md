Now the **UML Virtual Machine** support **re-entrant Blocks** (true Closures).<br>
For example Fibonacci:<br>
`| fibonacci |`<br>
`fibonacci := [:n | `<br>
	`(n = 0) `<br>
	`ifTrue: [0] `<br>
	`ifFalse: [(n = 1) `<br>
		`ifTrue: [1] `<br>
		`ifFalse: [(fibonacci value: n-1) + (fibonacci value: n-2)]]].`<br>

`fibonacci value: 9.`<br>
or Factorial:<br>
`| factorial |`
`factorial := [:n | `
	`(n = 1) `
	`ifTrue: [1] `
	`ifFalse: [(factorial value: n - 1) * n]].`

`factorial value: 5.`


