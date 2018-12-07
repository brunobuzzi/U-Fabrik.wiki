Now the **UML Virtual Machine** support **re-entrant Blocks** (true Closures).
For example Fibonacci:
`| fibonacci |`
`fibonacci := [:n | `
	`(n = 0) `
	`ifTrue: [0] `
	`ifFalse: [(n = 1) `
					`ifTrue: [1] `
					`ifFalse: [(fibonacci value: n-1) + (fibonacci value: n-2)]]].`

`fibonacci value: 9.`
or Factorial:
`| factorial |`
`factorial := [:n | `
	`(n = 1) `
	`ifTrue: [1] `
	`ifFalse: [(factorial value: n - 1) * n]].`

`factorial value: 5.`


