```
//
// Foo.swift
// Copyright
//

import UIKit


final class Foo: UIViewController {

	// MARK: - Properties
	
	let example: String = ""
	
	
	// MARK: Private
	
	private var viewModel: ViewModel?
}


// MARK: - Internal

extension Foo {

	func configureWithSomething() {}
}


// MARK: - UIViewController Overrides

extension Foo {

	override func viewDidLoad() {
		super.viewDidLoad()
		
		title = "Hello, World"
	}
}


// MARK: - Constants

extension Foo {
	
	enum Segue: String {
		case presentSettings
	}
}


// MARK: - Private

private extension Foo {

	func loadData() {}
}


// MARK: - <Protocol>

extension Foo: Protocol {
	
	func requiredProtocolMethod() { }
}
```