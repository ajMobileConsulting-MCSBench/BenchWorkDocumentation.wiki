✅ **_Summary Table_**
| Concept | Description |
| --- | --- |
| Protocol | Blueprint of behavior |
| Extension | Add shared implementation |
| Composition | Combine protocols to form requirements |
| Associated Types | Define generic placeholder types |
| POP > OOP | Safer, more flexible, promotes reuse via composition |
| Great With | SwiftUI, Combine, Values Types, Unit Testing |

---

- Protocol-Oriented Programming (POP) is a programming paradigm where protocols, not classes, are the primary building blocks for designing systems.

---

🔧 **_Why Use POP?_**
_Before POP, Swift (like Objective-C) emphasized class inheritance, leading to:_
- Deep class hierarchies
- Fragile base classes
- Difficulty reusing isolated behaviors

_POP solves these issues by:_
- Encouraging modular, composable components
- Promoting code reuse via protocol extensions
- Enabling value-type-centric design, especially with structs

---

 🆚 **_POP vs OOP_**
| Feature | OOP (Object-Oriented) | POP (Protocol-Oriented) |
| --- | --- | --- |
| Core unit | Class | Protocol |
| Behavior sharing | Inheritance | Composition (via protocols) | 
| Reuse strategy | Subclassing | Conformance & extensions |
| Tightly coupled? | Yes | No |
| Multiple inheritance? | ❌ (via subclassing only) | ✅ (via protocol composition) |
| Value types? | Limited | Fully supported (`struct, enum`) |

---

✅ **_Protocol-Oriented Programming in Practice_**

1. _Define Behavior with a Protocol_

```swift
protocol Identifiable {
     var id: String { get }
}
```

2. _Adopt in Structs, Classes, or Enums_
```swift
struct User: Identifiable {
     let id: String 
     let name: String
}
```

3. _Provide Default Behavior_
```swift
extension Identifiable {
     func describe() -> String {
          return "My ID is \(id)"
     }
}
```

> **_✅ This allows default implementations without subclassing._**

---

🧠 **_Key POP Features in Swift_**

1. ✅ _Protocol Extension_
Add shared behavior without needing a superclass.
```swift
protocol Drawable {
     func draw()
}
```
Allow conforming types automatically get a `draw()` maethod – but they can still override it.

2. ✅ _Protocol Composition_
You can combine multiple protocols into one requirement.
```swift
func configure<T: Codable & Identifiable> (_ value: T) {
    print("Configured: \(value.id)")
}
```
> _**Equivalent to multiple inheritance, without subclassing.**_

3. ✅ _Associated Types_
Define placeholder types in protocols.
```swift
protocol Repository { 
     associatedtype Model
     func fetch() -> [Model]
}
```
Conforming types provide the concrete `Model` type.

4. ✅ _Value Types + Protocols_
Protocols work great with `struct` and `enum` (value types), enabling safe and efficient memory handling.
```swift
struct Point: Equatable, Hashable {}
```
This is basis for POP in Swift collections, diffing, and hashing systems.

🧪 Advanced POP Example
```swift
protocol Cacheable {
     var cacheKey: String { get }
}

extension Cacheable {
     var cacheKey: String {
          return "\(Self.self)_ \(UUID().uuidString)"
     }
}

struct ImageResource: Cacheable {}
struct Document: Cacheable {}
```
- shared behavior via protocol extensions
- No inheritance tree needed
- Types remain flexible and composable

---

❗️ **_When POP Can Be Misused_** 
- Overusing protocols can cause "protocol bloat"
- If you need shared state, POP with struct may not suffice – may need classes
- Protocols with associated types can limit generally (can't use them as existential types)

---

🧠 POP in Swift Frameworks
- SwiftUI relies heavily on POP:
   - `View, identifiable Equatable, Hashable, Shape, ButtonStyle`
- Combine:
   - `Publisher, Subscriber` are protocol-based
- Foundation:
   - `Codable, CustomStringConvertible, Collection, etc.`



