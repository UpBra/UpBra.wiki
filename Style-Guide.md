# Style Guide

### Quick Example
```
//
// ExampleViewController.swift
// Copyright © 2021 <OrganizationName>. All rights reserved.
//

import UIKit


class ExampleViewController: UIViewController {

	let viewModel = ViewModel()


	// MARK: - View Lifecycle

	override func loadView() {
		view = View()
	}

	override func viewDidLoad() {
		super.viewDidLoad()

		print("example")
	}

	override func viewDidAppear(_ animated: Bool) {
		super.viewDidAppear(animated)

		print("example")
	}


	// MARK: - Public / Internal

	func publicAccessMethod() {
		print("example")
	}


	// MARK: - Private

	private var customView: View { view as! View }
	private var subscribers = Set<AnyCancellable>()
}
```


# General

1. Don't fight Xcode.
	- Xcode has preset autocomplete mechanisms. Style guide rules should not fight these standards.
	- Type "viewDidLoad" within a UIViewController interface and hit tab to autocomplete - opening bracket is on the same line as the method signature. Type UIView.animateWithDuration and autocomplete the animation and completion blocks.... lets not fight against Xcodes autocomplete.

```
class TheViewController: UIViewController {

	override func viewDidLoad() {
		super.viewDidLoad()

		UIView.animate(withDuration: 0.3) {
			print("example")
		}
	}
}
```

2. Whitespace should be used liberally to aid in readability.
	- When reading a book there is more whitespace at the beginning of each chapter. Paragraphs are indented. The same style should be applied to code.
	- Pragma marks are new chapters in the book - they should be preceeded by two empty newlines.
	- Guard statements are their own paragraph at the beginning of a method; return statements are their own paragraph at the end of a method. Paragraphs should be separated by one empty newline.
	- There should never be an empty newline at the beginning or end of a method.

3. Method naming should give context. Prefer named parameters over generic prepositions like `with`.

```
func configure(with foo: Foo, and color: UIColor) { }		// No
func configure(withFoo foo: Foo, color: UIColor) { }		// Yes
func configureWithFoo(_ foo: Foo, color: UIColor) { }		// Yes
```


# File Headers
- The project file includes an IDETemplateMacro [link](https://ordinarycoding.com/articles/creating-custom-file-header/) - new files should be created with headers generated using this macro.
- The header should be 4 commented out lines (as shown in the quick example):
	- Empty
	- Filename
	- Copyright
	- Empty


# Whitespace
- The project uses tabs for indentation.
- Do not commit whitespace only lines (lines that only contain indentation)
	- Configure Xcode preferences to automatically trim whitespace-only newlines


# Spacing
1. New chapters are preceded with two empty newlines.
	- The first class definition in a file.
	- Pragma marks.

```
//
// ExampleViewController.swift
// Copyright © 2021 <OrganizationName>. All rights reserved.
//

import UIKit


class ExampleViewController: UIViewController {

	let viewModel = ViewModel()


	// MARK: - View Lifecycle

	override func loadView() {
		view = View()
	}
}


// MARK: - <SomeProtocol>

extension ExampleViewController: SomeProtocol {

	func someProtocolMethod() {
		print("example")
	}
}
```

2. Paragraphs are separated with one empty newline.
	- Guard statements.
	- Return statements.
	- Other logical groupings.

```
func configureWithThing(_ thing: String?) -> URL? {
	guard let thing = thing else { return nil }

	let url = URL(string: thing)

	return url
}
```

3. Single-line guard and if/let statements.
	- Guard statements and if/lets should be kept to a single line


# File Structure
In a typical file the following structure should be followed (some of these sections will be omitted if not necessary)
	- Class definition
		- public properties
		- view lifecycle
		- overrides
		- public methods
		- private properties / methods
	- Constants
		- Static properties
		- Enums
		- ViewModel definition
	- View
		- Custom UIView subclass
	- Protocol implementations
