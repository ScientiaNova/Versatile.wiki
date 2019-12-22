# Overview

 Although the base of Versatile was created by only one person, from the very beginning it was intended to be a mod made by the community for the community. As such contributions in the form of Pull Requests, whether it's for fixing a bug, expanding upon a feature or digging into a whole new part of MC, are highly appreciated. However, to prevent everything from turning into a mess as best as possible, there are a couple of rules that need to be followed for a PR to be approved:

## Make it readable
 There's no doubt that this is a big library and refactoring isn't too uncommon. As such, it's important to maintain readability, so we can easily understand what a piece of code does in the case it needs to be changed. This doesn't mean you should comment everything out, instead make the code explain itself. So, please:
 - properly name all your fields and functions. Don't just use short abbreviations, even if it is a local variable used in a small scope
 - don't use the same chunk of code in multiple places. Use functions or properties with custom getters where it makes sense
 - don't have a bunch of chained function calls on one big line. Spread them across multiple lines, such that most things are visible
 - if a function returns nothing or an empty value if a predicate isn't met, do the check for if the predicate isn't met before the code that's run otherwise

## If it's Kotlin, keep it Kotlinic
 This library is made in Kotlin, which isn't a programming language that all Minecraft modders know too well. As such, if you don't really know Kotlin, you're better off writing a pull request in Java and having the code be properly converted afterwards instead of just clicking a button to convert your Java code to Kotlin code. Although it might be converted into the proper syntax, you can't automatically convert everything into the proper Kotlin way of doing things. If you are using Kotlin however, it's highly encouraged that you:
 - use string interpolation
 - use extension functions instead of helper functions inside of objects
 - use the short way of declaring functions
 - use if, else, when, try and catch as expressions
 - create DSL builders instead of chained builders
 - use Kotlin's way of avoiding nulls, whether it's by using `?:`, `?.` or `?.let{}`, instead of the classic `== null`
 - add @JvmOverloads, @JvmStatic, and @JvmField accordingly to make the life of people using Java a bit easier

## Use the right code style
 Consistency definitely goes hand in hand with readability and avoiding confusion. As such, having a consistent code style is very important. This includes: 
 - using Java/Kotlin's common naming conventions. Although everyone should already be familiar with them, it does sometimes happen for developers who don't mainly use Java or Kotlin to make a mistake. For the most part, the common naming conventions includes:
   - using UpperCamelCase for the names of classes (including Kotlin's objects), interfaces and enum classes
   - using lowerCamelCase for field/property and method names
   - using SCREAMING_SNAKE_CASE for constants and enum values
 - using functional where possible and Object-Oriented code everywhere else. It's highly encouraged to use interfaces instead of base classes that aren't meant to instantiated themselves
 - using either mutable variables that hold immutable values or immutable variables that hold mutable values as much as possible

 I hope that that long list didn't discourage you from contributing. I'd like to think that most pull requests would end up fine without their author having previously read that, but I still think it's very important to have this, especially for larger pull requests. As always, thank you for every contribution. I appreciate it, even if it doesn't end up getting merged.