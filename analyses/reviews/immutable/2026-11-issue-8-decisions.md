# Immutable analysis: working decisions

> **Based on:** the [spec review](2026-11-issue-8-spec-review.md) of [`analyses/Immutable.md`](https://github.com/AaronGreenhouse/rust-java-analyzer/blob/90f737b2f413bd9de3702ea99e2391cf6811c33f/analyses/Immutable.md) at commit [90f737b](https://github.com/AaronGreenhouse/rust-java-analyzer/tree/90f737b2f413bd9de3702ea99e2391cf6811c33f).
>
> **Issue:** #8 · **Status:** in progress. This document is updated as decisions are made. Once they are applied to the spec and the tests, it will say in which commit, and it will not be edited after that.

A record of what we decide while working through the spec review. Nothing here is in the spec or the tests yet.

Guiding principle: this is a toy project. Choose the simplest fix that keeps the analysis as sound as possible, even when that makes it stricter than it needs to be.

## Design principles

These apply to every decision. Decisions made before a principle was adopted have been checked against it.

### P1. Library class files are for name resolution only

**Principle.** Library class files may be read for name resolution, because Java's scoping rules require it. The rules of the analysis must not depend on what is in library class files. Anything a rule needs to know about a library type is hard-coded in the spec instead.

**Why.** Correct name resolution can't avoid class files. For example, inside `class M extends AbstractMap<K, V>`, the simple name `Entry` means the inherited `Map.Entry`, and only `AbstractMap`'s class file shows that. But keeping the rules themselves free of class files keeps the analysis simple, and makes each rule's behavior on library types visible in the spec.

**Change to `analyses/Immutable.md`.** In Scope, replace the paragraph that begins "The analyzed source is assumed to compile" with:

> The analyzed source is assumed to compile. So the analyzer has, at minimum, the class files of the Java standard library, along with any other libraries the source needs. It may read them for name resolution only: to find the types in a package, and the member types and supertypes of library types, as Java's scoping rules require (JLS §6.4.1, §8.5). The rules themselves do not depend on the contents of library class files. What a rule needs to know about a library type, such as which library types are trusted to be immutable, is given in this specification. Being able to read a library type does not make it part of the analyzed source.

**Earlier decisions checked against it.**

- **1.4a:** the trusted library types are a hard-coded list. It complies.
- **1.1:** IMM-LAMBDA counts abstract methods inherited from superinterfaces. A library superinterface used to make an interface an IMM-SUPERINTERFACE error anyway. Under 1.10, the only library superinterfaces allowed are those on its list, which gives their abstract methods. It complies once 1.10 is applied.
- **The others** don't involve library types.

Sections and numbers follow the review, so decision 1.2 answers review item 1.2. Review items with no decision yet are listed under [Open](#open).

**Progress:** review items 1.1 to 1.20 are processed. Items 4.6, 4.1, 2.3 and 2.7 are settled along the way, by 1.10 and 1.13. Next is review item 1.21, cyclic type references. Items 1.21 onward are not processed yet, even where the Open list already has a proposal for them.

Review bullets that need no decision are not recorded below. In 1.3 and 1.4, those bullets only confirm that the spec covers something. One exception: the fifth bullet of 1.4, which suggests calling an enum with constant bodies "implicitly sealed". We left the spec's wording as it is, because 1.5a gives sealed classes no positive result.

## 1. Missing corner cases

### 1.1 Lambdas and method references with intersection target types

**Rule:** IMM-LAMBDA. At most one abstract method is an error.

**Problem.** A cast can give a lambda or method reference an intersection target type, such as `(Runnable & Tag) () -> n[0]++`. The object is then a `Tag`. If `Tag` is an immutable interface with no abstract methods of its own, the current check at the interface's declaration passes, so nothing is reported. That makes the spec's claim that the declaration check is "enough, and still sound" false.

**Decision.** Make the declaration check stricter rather than check casts:

> Rule IMM-LAMBDA: It is an error for an immutable interface that is not `sealed` to have at most one abstract method. Abstract methods are counted as for a functional interface (JLS §9.8): they include methods inherited from superinterfaces, and they don't include default methods, static methods, or abstract methods that match a public method of `java.lang.Object`.

**Superseded in part by 1.13b:** the way abstract methods are counted. The rule's final wording is in 1.13b.

**Why it is sound.** In an intersection target, the abstract methods of all the components together must reduce to exactly one. So an immutable component of the intersection has at most one abstract method of its own, and the new rule reports it. An interface with exactly one abstract method is a functional interface, so the direct case is still caught too.

**Why it is simple.** It is still checked only at declarations, with the same method counting as before. No casts, target typing, or type inference are needed.

**Cost.** Immutable marker interfaces (no abstract methods) are no longer allowed. We accept this because they aren't useful for an immutable type anyway.

**Sealed interfaces are exempt.** The "not `sealed`" part of the rule allows an immutable sealed interface with at most one abstract method, such as `Expr` with only `eval()`. This is sound because a lambda or method reference can never be an instance of a sealed interface: its class can't be named in the `permits` clause. Checked with javac 26: `(Runnable & Tag) () -> {}` compiles when `Tag` is an ordinary interface, but is rejected when `Tag` is sealed, whether `Tag` has zero or one abstract methods and in either order in the cast.

**Effect on the tests.**

- `anonymous/LambdaSatisfied.java`: `Marker` (no abstract methods), `Defaults` (only default and static methods), and `Identity` (only `Object` methods) become IMM-LAMBDA violations. Move them to `LambdaViolated.java`, and add a case for the intersection cast.
- Many test files use empty `@Immutable` interfaces as fixtures. Every error is marked, so each one would need an IMM-LAMBDA error comment. It is simpler to give each fixture two abstract methods. They include:
  - `Badge` in `anonymous/AnonymousViolated.java`.
  - `ImmutableParent`, `OtherImmutableParent`, `ImmutableGenericParent`, `ImmutableNestedParent`, and `NoSuperinterfaces` in `supertypes/SuperinterfaceSatisfied.java`.
  - `ImmutableSibling` in `supertypes/SuperinterfaceViolated.java`.
  - `Shape` and `Container` in `subtypes/SubinterfaceSatisfied.java`.
  - `Animal` and `Bag` in `subtypes/SubinterfaceViolated.java`.
  - `MarkedInterface` in `marker/MarkedTypes.java`.
  - `Lendable` and `Rule` in `nested/InnerSatisfied.java`.
  - `Color` in `fieldtypes/FieldTypeImmutableTypes.java`.
  - `Figure` in `crosspackage/lib/`.

  Any other interface with one abstract method would need the same treatment. Annotation interfaces are not affected, because only IMM-ANNOTATION applies to them.

### 1.2 `java.lang.reflect.Proxy`

**Rule:** Limitations. Classes created at run time are not checked.

**Problem.** `Proxy.newProxyInstance(loader, new Class<?>[] {Badge.class}, handler)` creates an instance of an immutable interface without any declaration in the source. Its behavior, and in effect its state, lives in an `InvocationHandler`, which may be mutable. Limitations mentions reflection only as a way to change final fields, not as a way to implement an immutable type.

**Decision.** Don't check it. Add a bullet to Limitations in `analyses/Immutable.md`, after "Changing final fields by other means":

> - **Classes created at run time.** `java.lang.reflect.Proxy`, and other classes generated at run time, such as by bytecode libraries, can implement an immutable interface or extend an immutable class without a declaration in the analyzed source. Such a class is not checked, and may be mutable. For example, a proxy's state lives in its `InvocationHandler`.

**Why.** Finding `Proxy` calls would need expression analysis, and it still couldn't catch generated bytecode. This is the same kind of hole as the reflection and native-code bullet that is already there, so listing it keeps the guarantee honest at no cost.

**Effect on the tests.** None. Limitations are not tested.

### 1.3 Records

The review raised two points about records. Both are decided.

#### 1.3a Where a record component's result goes

**Rule:** IMM-FINAL-CLASS and IMM-FIELD-TYPE. A record component's result goes on the component.

**Problem.** A record's component fields have no field declaration in the source. The spec doesn't say where their IMM-FINAL-CLASS and IMM-FIELD-TYPE results go. Only the test conventions in `package-info.java` mention record components as a place for a result.

**Decision.** Report the result on the record component in the record header. The component stands in for the field declaration. Add this paragraph to `analyses/Immutable.md`, after the paragraph on fields in enum constant bodies:

> A field that comes from a record component has no field declaration in the source. Its results, for IMM-FINAL-CLASS and IMM-FIELD-TYPE, are reported on the record component in the record header, which stands in for the field declaration.

**Why.** The component is the only place in the source that declares the field, and it has the field's name and type.

**Effect on the tests.** None. The tests already put these results on the components, for example `Reading` in `finalfields/FinalClassSatisfied.java`.

#### 1.3b Annotations within a type

**Rule:** IMM-FIELD-TYPE. Annotations within a type are ignored. The review raised this under records, but it applies to the type of every field and record component.

**Problem.** Since Java 8, type annotations (`@Target(ElementType.TYPE_USE)`) can appear inside a type, not only before a declaration (JLS §9.7.4). The type that IMM-FIELD-TYPE resolves can then contain annotations:

```java
record Payment(@NonNull Money amount) {}    // before a record component's type
final java.lang.@NonNull String name;       // inside a qualified name
final Map.@NonNull Entry<K, V> entry;       // inside a nested type name
final List<@NonNull Money> items;           // inside a type argument
final int @NonNull [] counts;               // on an array dimension
```

`java.lang.@NonNull String` is not a plain dotted name, so a resolver that expects `a.b.C` won't match it. The spec doesn't say what to do.

**Decision.** Add this sentence to the IMM-FIELD-TYPE section of `analyses/Immutable.md`, after the "In particular" list:

> Annotations within a type, such as `java.lang.@NonNull String` or `List<@NonNull Foo>`, are ignored when the type is resolved. They do not affect whether the type is immutable.

**Why.** It is a resolution detail, not a change to any rule. `@Immutable` can only be placed on a type declaration, so writing it inside a type doesn't compile, and it can't make a type immutable that way. A resolver that mishandled these annotations would most likely fail to resolve the type and report "not immutable", which is safe. But that would be a false error, so the spec should rule it out.

**Effect on the tests (mandatory).** Add `fieldtypes/FieldTypeTypeAnnotations.java`. It declares its own unmarked `@Target(ElementType.TYPE_USE)` annotation, `@Tagged`, plus immutable and mutable fixture types. Every result is marked, so that the analyzer is shown to give the same answer as for the bare type. It covers:

- **Satisfied, immutable class:**
  - `@Tagged` in modifier position: `@Tagged final Money a;`.
  - `@Tagged` before the type: `final @Tagged Money b;`.
  - Inside a fully qualified name: `final io.github.aarongreenhouse.testcases.immutable.fieldtypes.@Tagged Money c;`.
  - Inside a nested type name: `final Holder.@Tagged Inner d;`.
- **Satisfied, other cases:**
  - Inside a type argument of an immutable generic type: `final Box<@Tagged Wallet> e;`. The type argument is mutable, but that doesn't matter.
  - On a primitive: `final @Tagged int f;`.
  - On a record component: `record Payment(@Tagged Money amount)`.
- **Violated, the annotation does not hide the type:**
  - On a mutable source type: `final @Tagged Wallet g;`.
  - On a library type: `final java.lang.@Tagged String h;`.
  - On an array dimension: `final int @Tagged [] i;`, and on an array's element type: `final @Tagged Money[] j;`.

Also add a sentence to `fieldtypes/package-info.java`: "Annotations within a type are ignored."

### 1.4 Enums

The review raised two gaps about enums, 1.4a and 1.4b, and proposed one test, 1.4c. All three are decided.

#### 1.4a The fields of `java.lang.Enum`, and trusted library types

**Rule:** IMM-FIELD-TYPE and Scope. A short list of library types is trusted to be immutable.

**Problem.** IMM-SUPERCLASS allows `java.lang.Enum` as a superclass, but `Enum` declares `private final String name`. Since `String` is outside the analyzed source, the field-type rule calls it not immutable. So trusting `Enum` already assumes that `String` is immutable, while a `String` field in an immutable class is an error. That is inconsistent, and it makes almost no realistic immutable class pass. The spec lists trusted library types as future work.

**Decision.** Trust a hard-coded list of library types as immutable. A field of one of these types satisfies IMM-FIELD-TYPE:

- `java.lang.String`
- the boxed primitive types: `java.lang.Boolean`, `Byte`, `Character`, `Short`, `Integer`, `Long`, `Float`, and `Double`

A type is on the list only if it is `final` and immutable as observed through its API. It must be `final` because the analysis can't see library subclasses, so a non-final type could be replaced by a mutable subclass. "As observed through its API" covers `String`, which caches its hash code in a field it sets later, a change that no caller can see.

These are not on the list:

- **`BigInteger` and `BigDecimal`:** they are not `final`.
- **`Optional`, `List.of(...)` and other containers:** they are only as immutable as their contents.
- **`java.time` types:** they qualify, but are left out to keep the list short. They can be added later.

Changes to `analyses/Immutable.md`:

- **Scope:** replace the last sentence of the bullet on types outside the analyzed source ("Library types that are known to be immutable, such as `String`, are a planned addition") with: "The exceptions are also the trusted library types listed under [Field types must be immutable](#field-types-must-be-immutable). `Object`, `Enum`, and `Record` are trusted, too: as superclasses, their own fields are not checked."
- **IMM-FIELD-TYPE:** add a case to the list, "a trusted library type: `java.lang.String` or a boxed primitive type", and add a paragraph giving the list and the two conditions above.
- **Future work:** reduce the "Known immutable library types" item to extending the list, for example with `java.time` types.

**Why.** It is consistent with trusting `Enum`, and it makes the analysis usable on ordinary classes. It is simple: after name resolution, the check compares a fully qualified name against a fixed list. The resolver already tells `java.lang.String` apart from a source class named `String`. Requiring `final` keeps it sound.

**Effect on the tests.**

- Add `fieldtypes/FieldTypeTrustedTypes.java`. It marks a field of each trusted type as satisfied, including a static `String` field and a fully qualified `java.lang.String`. It also includes near-misses marked as violated: `BigInteger`, `BigDecimal`, and `Optional<String>`. And it covers a source class named `String` that is not immutable: a field of that type is violated, because it does not resolve to `java.lang.String`.
- `fieldtypes/FieldTypeOutsideSource.java`: move the `String` and `Integer` fields (`name`, `age`, and `PREFIX`) to the new file. Change the comment at the top of the file to say that types outside the analyzed source are not immutable unless they are trusted.
- No other tests change. No other test file declares a field of a trusted type. `String` and `Integer` appear elsewhere only as method types and type arguments.

#### 1.4b Fields generated by the compiler

**Rule:** IMM-FINAL-CLASS and IMM-FIELD-TYPE, and Limitations. Only fields in the source are checked.

**Problem.** javac adds fields that are not in the source. Every enum gets `private static final E[] $VALUES`, which backs `values()`. Inner, local, and anonymous classes get fields such as `this$0`, for the enclosing instance, and `val$x`, for each captured local variable. `$VALUES` is a mutable array in the enum's static state, which seems to contradict the Summary's claim that an immutable type's static fields cannot change. The spec doesn't say whether these fields count.

**Decision.** Only fields that appear in the source are checked: declared fields, the fields of record components, and enum constants. Compiler-generated fields are ignored. Two changes to `analyses/Immutable.md`:

- **Fields must be final:** after "These rules apply to all declared fields, both `static` and instance fields", add: "Only fields that appear in the source are checked: declared fields, the fields that come from record components, and enum constants. Fields that the compiler adds, such as an enum's `$VALUES` array or an inner class's `this$0`, are not checked."
- **Limitations:** add a bullet:

  > - **Fields generated by the compiler.** The compiler adds fields that are not in the source, such as the `$VALUES` array behind an enum's `values()` method. They are not checked. Source code cannot refer to them, and `values()` returns a copy of the array, so they can be changed only by the means listed under "Changing final fields by other means".

**Why it is sound.** No code in the source can reach these fields:

- **`$VALUES`:** source code can't refer to it. Checked with javac 26: `$VALUES[0] = B;` inside an enum is rejected with "cannot find symbol". `values()` returns a copy, so the array itself never escapes. Only reflection or native code can change it, which Limitations already covers.
- **`this$0` and `val$x`:** they exist only in inner, local, and anonymous classes. None of these can be immutable: IMM-INNER rejects a marked inner or local class, and IMM-ANONYMOUS rejects an anonymous class of an immutable type. So their fields never need checking.

**Why it is simple.** The analyzer works on source only, so these fields are already invisible to it. The decision only writes down what it already does.

**Effect on the tests.** None. There is nothing in the source to mark.

#### 1.4c Static fields in enum constant bodies

**Rule:** IMM-FINAL-CLASS and IMM-FIELD-TYPE. Tests only.

**Problem.** Since Java 16, an enum constant's class body can declare `static` fields (JEP 395). Checked with javac: `RED { static int hits; }` compiles at release 26, the project's release, and is rejected at release 15. The spec already covers these fields: the field rules apply to "all declared fields, both `static` and instance", and fields in a constant body are "checked as if they were declared in the enum itself". But the tests have only instance fields in constant bodies. An analyzer that skipped static fields in an anonymous class body would pass every test.

**Decision.** No spec change. Add a static field that passes and one that fails to each constant-body test, and one static field marked not applicable to each non-immutable enum:

- **`finalfields/FinalEnumConstantBody.java`:**
  - In `RED`: `static int hits;` is IMM-FINAL-CLASS violated, and `static final int MAX = 5;` is IMM-FINAL-CLASS satisfied (declared final).
  - In `ON` of `Lamp`: `static int count;` is IMM-FINAL-CLASS not applicable.
- **`fieldtypes/FieldTypeEnumConstantBody.java`:**
  - In `HIGH`: `static final int[] LEVELS = {1, 2};` is IMM-FIELD-TYPE violated (array type), and `static final int STEP = 1;` is IMM-FIELD-TYPE satisfied (primitive type).
  - In `LOUD` of `Volume`: `static final int[] RANGE = {1, 2};` is IMM-FIELD-TYPE not applicable.

**Why.** It is cheap, and it covers a case that is easy to get wrong. A constant body is an anonymous class, and some parsers and analyzers handle the static members of an anonymous class differently from those of a named class.

### 1.5 Sealed hierarchies

The review raised two gaps about sealed hierarchies. Both are decided. Its other bullets confirm that the spec and the tests already cover IMM-LAMBDA for sealed interfaces, and implicit `permits` (`Token`).

#### 1.5a No closed-world result for sealed classes

**Rule:** IMM-SUBCLASS. A sealed class gets no "trivially satisfied" result.

**Problem.** Suppose every permitted subclass of a sealed class is in the source and is `final`, sealed, or a record. Then the hierarchy is closed, like a `final` class. The review suggests giving such a class the "trivially satisfied" IMM-SUBCLASS positive that `final` classes get. The spec currently says nothing about sealed classes here.

**Decision.** Don't treat sealed hierarchies as closed. Add this paragraph to `analyses/Immutable.md`, after the list of classes that trivially satisfy IMM-SUBCLASS:

> A `sealed` class is not in this list. It receives no IMM-SUBCLASS result of its own, and each of its permitted subclasses is checked by IMM-SUBCLASS like any other subclass.

**Why.**

- **Soundness doesn't change.** Each permitted subclass is already checked by IMM-SUBCLASS, so every error is caught either way. The positive would only make the report nicer.
- **It is simpler.** The analyzer doesn't have to walk the permitted subclasses, follow nested `sealed` levels, or stop at a `non-sealed` class.
- **It avoids a misleading result.** Without a module, a permitted subclass must be in the same package, but it can still come from a class file compiled separately. A "closed" positive would claim something the analysis didn't check.

**Effect on the tests.** None. `Payment` in `subtypes/SubclassViolated.java` already gets no IMM-SUBCLASS result of its own.

#### 1.5b The `permits` clause gets no result

**Rule:** IMM-SUBCLASS and IMM-SUBINTERFACE. A result for a permitted subtype goes on the subtype's own clause.

**Problem.** When a `permits` clause names a subtype that is not marked, the spec doesn't say whether the error goes on the `permits` clause, on the subtype, or on both. The tests put it only on the subtype's `extends` or `implements` clause. That already follows the spec's general rule for where subtype results go, but the spec doesn't say so for `permits`.

**Decision.** Add this sentence to the paragraph in `analyses/Immutable.md` on where subtype results are reported, the one that begins "Each result is reported on the subtype's `extends` or `implements` clause":

> The `permits` clause of a sealed type receives no result. An unmarked permitted subtype is reported on its own `extends` or `implements` clause, like any other subtype.

**Why.** It reuses the existing placement rule, so each error is reported once, in one place.

**Effect on the tests.** None. `Card` in `subtypes/SubclassViolated.java` and `Feathers` in `subtypes/SubinterfaceViolated.java` already follow it.

### 1.6 Generics

The review raised two points about generics. 1.6b is decided, and 1.6a is deferred to 2.4. Its other bullets confirm that the spec and the tests already cover type variables, and parameterized, wildcard, raw, and intersection types.

#### 1.6a The guarantee holds only when there are no errors (deferred to 2.4)

**Rule:** the meaning of the overall result.

**Problem.** The IMM-FIELD-TYPE section says a parameterized type such as `Box<Loose>` satisfies the rule whatever its type arguments, because `Box` cannot have a field of type `T`. That is true only if `Box` itself has no errors. A marked type counts as immutable even when it has errors, as `Flawed` in `fieldtypes/FieldTypeImmutableTypes.java` relies on. So the real guarantee is conditional: if the analysis reports no errors, every marked type is immutable. The spec never says so.

**Decision.** Deferred. Decide it once, under review item 2.4, which is about what a positive result and the overall guarantee mean. Review item 4.8 raises the same point about the same sentence, so 2.4 should cover 1.6a and 4.8 together.

#### 1.6b A type parameter shadows a type of the same name

**Rule:** IMM-FIELD-TYPE. Field types are resolved with Java's scoping rules.

**Problem.** A type parameter can have the same name as a class:

```java
@Immutable class Label {}

@Immutable
class Shadow<Label> {
    final Label value = null;   // Label is the type variable, not the class
}
```

Inside `Shadow`, `Label` means the type parameter, so the field is an IMM-FIELD-TYPE error. A resolver that ignores type-parameter scopes would find the immutable class `Label` and report the field as satisfied. That is a missed error, so it is a soundness bug.

**Decision.** Add this sentence to the IMM-FIELD-TYPE section of `analyses/Immutable.md`, next to the type-variable bullet:

> A field's type is resolved using Java's scoping rules (JLS §6.3, §6.4.1). In particular, a type parameter shadows a type of the same name, so in `class Shadow<Label>` the name `Label` means the type variable.

**Why.** It is one sentence, and it closes a soundness hole. The other ways a type variable could shadow a name in a field's type are already ruled out:

- **Methods' type parameters:** fields can't use them.
- **Static nested classes:** a static nested class can't see the enclosing class's type parameters.
- **Inner classes:** an inner class can't be immutable (IMM-INNER).

**Effect on the tests.** In `fieldtypes/FieldTypeTypeVariables.java`, which already declares the immutable class `Label`, add:

```java
@Immutable
class Shadow<Label> {
    // IMM-FIELD-TYPE violated: the type variable Label shadows the immutable class
    // Label, and is treated as a mutable type
    final Label value = null;
}
```

### 1.7 Arrays

Covered. No change. `fieldtypes/FieldTypeArrays.java` has every case the review lists: C-style brackets, multiple declarators, mixed brackets, varargs record components, and array fields that are static, interface constants, record components, or in an enum. Arrays of type variables are in `FieldTypeTypeVariables.java`, and arrays with type annotations are part of 1.3b.

### 1.8 Primitives, boxed types, String, JDK types

Superseded by 1.4a. The review says these types are all treated as not immutable. Decision 1.4a makes `String` and the boxed primitive types trusted. Other JDK types are still not immutable.

### 1.9 Static vs instance fields

**Rule:** Limitations. Static fields read during class initialization are not checked.

**Problem.** The field rules already cover static fields, and the tests have them throughout. But while a type is being initialized, code can read one of its `static final` fields before the field is assigned. That code sees the default value, `null` or `0`, and later sees the real value. This is the static counterpart of `this` escaping a constructor. Checked with javac 26 and java:

```java
final class Late {
    static final Late FIRST = Peek.peek();     // runs while Late is being initialized
    static final Late SECOND = new Late();
}
class Peek {
    static Late snapshot;
    static Late peek() { snapshot = Late.SECOND; return null; }
}
```

`Peek` saw `SECOND` as `null`, and `SECOND` was then non-null. The same happens across two classes whose static initializers refer to each other (JLS §12.4.2). Strictly, the Summary's wording ("cannot change after the type is initialized") still holds, because the change happens before `Late` has finished initializing. But a reader can easily miss that qualifier.

**Decision.** Don't check it. Add a bullet to Limitations in `analyses/Immutable.md`, after "`this` escaping during construction":

> - **Reading static fields during class initialization.** Code that runs while an immutable type is being initialized, including code in another class reached through a cycle of static initializers, can read a static final field before it is assigned and see its default value (JLS §12.4.2). The guarantee for static fields begins once the type is initialized.

**Why.** Detecting it would mean analyzing initializer expressions and the order in which classes are initialized, which is well beyond a declaration-only analysis. The `this` escape bullet already handles instance fields the same way.

**Effect on the tests.** None. Limitations are not tested.

### 1.10 Interface constants (also settles 4.6)

**Rule:** IMM-SUPERINTERFACE, which now applies to classes as well as interfaces, and Limitations.

**Problem.** The review marks interface constants as covered, but item 4.6 points out an inconsistency in how inherited constants are handled:

- **Interfaces:** IMM-SUPERINTERFACE requires each superinterface of an immutable interface to be immutable, so that inherited constants such as `int[] TABLE` are checked. So `@Immutable interface Shape extends Comparable<Shape>` is an error, as is `extends Cloneable`.
- **Classes:** an immutable class may implement any interface. The constants it inherits are listed as a limitation.

The risk is the same in both cases. An inherited constant can be reached through the immutable type's name: `Circle.TABLE[0] = 5` works as well as `Shape.TABLE[0] = 5`.

**Decision.** Check inherited constants for classes and interfaces alike, without reading class files (P1). Replace the IMM-SUPERINTERFACE paragraph, and the paragraph after it that begins "A class that is immutable does not need its superinterfaces to be immutable", with:

> Rule IMM-SUPERINTERFACE: If a class or interface is immutable, each of its direct superinterfaces must be *constant-safe*. It is an error if one is not. An immutable type with no superinterfaces satisfies the rule. An interface is constant-safe if it is one of:
>
> - an interface that is declared immutable. Its own fields are checked by the field rules.
> - an interface in the analyzed source whose declared fields all satisfy IMM-FIELD-TYPE, and whose direct superinterfaces are all constant-safe
> - one of the known constant-free library interfaces listed below
>
> Without this rule, a constant inherited from a superinterface, such as `int[] TABLE = {1, 2};`, would be part of the immutable type's static state without having its type checked.
>
> The known constant-free library interfaces declare no fields. Each is listed with its abstract methods, which IMM-LAMBDA counts:
>
> | Interface | Abstract methods |
> | --- | --- |
> | `java.lang.Comparable<T>` | `int compareTo(T)` |
> | `java.io.Serializable` | none |
> | `java.lang.Cloneable` | none |
> | `java.lang.Runnable` | `void run()` |
> | `java.lang.AutoCloseable` | `void close()` |
> | `java.lang.Iterable<T>` | `Iterator<T> iterator()` |
>
> Any other interface outside the analyzed source is not constant-safe, even if in fact it declares no constants.

Also:

- **Limitations:** remove the bullet "Interface constants inherited by an immutable class". The rule now covers them.
- **IMM-LAMBDA:** in the implementation note, add that abstract methods inherited from a known constant-free library interface are taken from the table, not from its class file.
- **Future work:** add "extending the list of known constant-free library interfaces".

**Why.**

- **Sound:** every inherited constant is either checked by IMM-FIELD-TYPE or comes from an interface known to declare none. An unknown library interface is reported.
- **Consistent:** the same rule for classes and interfaces, so the limitation goes away.
- **Simple, and complies with P1:** a walk up the source superinterfaces, plus a fixed list. The list was checked with `javap` against JDK 26: none of the six interfaces declares a field, and their abstract methods are as listed. `Iterable`'s `forEach` and `spliterator` are default methods.
- **Practical:** immutable classes and interfaces can now use `Comparable`, `Serializable` and the others.

Options considered and not taken:

- **Reading the superinterfaces' constants from class files:** this breaks P1. It would also make IMM-LAMBDA depend on class files whenever an immutable interface extends a library interface.
- **Lax for both:** drop IMM-SUPERINTERFACE, and widen the limitation to interfaces. Simpler, but less sound.
- **Strict for both:** immutable classes may implement only immutable interfaces. This rules out `Comparable` and `Serializable` everywhere.

**Effect on the tests.**

- **`supertypes/SuperinterfaceOfClass.java`:** rewrite it. Its classes, enum and record that implement `MutableConstants` (`int[] SHARED`) become IMM-SUPERINTERFACE violations, and the NOTE about the limitation goes. Add satisfied cases:
  - an immutable class implementing a source interface whose only constant is an `int`;
  - an immutable class implementing `Comparable` and `Serializable`.

  Also add a violated case: an immutable class implementing `java.util.RandomAccess`. It declares no constants, but it isn't on the list.
- **`supertypes/SuperinterfaceViolated.java`:**
  - `ExtendsLibraryInterface` (`extends Cloneable`) becomes satisfied, so move it to `SuperinterfaceSatisfied.java`. Replace it with an interface that extends `java.util.RandomAccess`.
  - `ExtendsUnmarkedChild` becomes satisfied, because `UnmarkedChild` declares no constants and its superinterface is immutable. `UnmarkedChild`'s own IMM-SUBINTERFACE error stays. Move it to the satisfied file with a note.
  - `ExtendsMutableGenericInterface` becomes satisfied, because `MutableGenericParent` declares no constants. Move it to the satisfied file.
  - `ExtendsMutableInterface`, `MutableListedFirst` and `MutableListedSecond` stay violated, because of `MutableParent`'s `int[] TABLE`.
  - Add a transitive case: a source interface with no constants of its own that extends `MutableParent` is not constant-safe, so an immutable interface that extends it is violated.
- **`anonymous/LambdaViolated.java` and `LambdaSatisfied.java`:** add `@Immutable interface Job extends Runnable {}`, violated with one abstract method inherited from the table. Also add one that extends `Runnable` and declares a second abstract method, which is satisfied.
- **`supertypes/package-info.java`:** update the description of IMM-SUPERINTERFACE.

### 1.11 Inherited fields

Covered. No change. Every way an immutable type can inherit a field is handled: an immutable superclass's fields are checked by its own field rules; the `Enum` exception is settled by 1.4a; and inherited interface constants are settled by 1.10. If a subclass hides an inherited field, each declaration is checked in its own class.

### 1.12 Nested, inner, local, and anonymous classes

The review raised three points. All are decided. The rest of the item confirms that the spec covers nested, inner, local, and anonymous classes.

#### 1.12a A member type named `Immutable` hides the imported annotation

**Rule:** IMM-MARK. The annotation's name is resolved with Java's scoping rules.

**Problem.** In a class body, a member type that is declared or inherited takes precedence over a single-type import of the same name (JLS §6.4.1). Checked with javac 26, for both a declared and an inherited member annotation:

```java
import io.github.aarongreenhouse.promises.Immutable;

class Outer {
    @interface Immutable {}
    @Immutable static class X {}       // Outer.Immutable: X is NOT marked
}

class ShadowBase { @interface Immutable {} }
class ShadowDerived extends ShadowBase {
    @Immutable static class Y {}       // the inherited ShadowBase.Immutable: Y is NOT marked
}
```

A resolver that looks only at the imports would treat `X` and `Y` as marked. Every other rule depends on IMM-MARK, so this matters even though the effect here is false errors rather than missed ones.

**Decision.** Add this to IMM-MARK in `analyses/Immutable.md`:

> The annotation's name is resolved using Java's scoping rules (JLS §6.4.1), like any other type name. A member type named `Immutable`, whether declared in the class or inherited from a supertype, hides an imported `Immutable`.

**Why.** It is one sentence, and it complies with P1. When the hiding member type is inherited from a library class, finding it needs class files, but that is name resolution.

**Effect on the tests.** Add `marker/ShadowedAnnotation.java`. It contains `Outer`, with `X`, and `ShadowBase` and `ShadowDerived`, with `Y`. `X` and `Y` are each marked "IMM-MARK not immutable", and each has an `int count;` field marked "IMM-FINAL-CLASS not applicable", as in `DecoyAnnotated.java`. A hiding member type inherited from a library class is not tested, because that would need a library with such a member.

#### 1.12b Qualified class instance creation with a body

**Rule:** IMM-ANONYMOUS. `o.new Kiosk() {}` is ignored.

**Problem.** To resolve `Kiosk` in `o.new Kiosk() {}`, the analyzer needs the type of the expression `o`. That is expression typing, which is more than a syntax tree and a name resolver provide.

**Decision.** Add this to IMM-ANONYMOUS in `analyses/Immutable.md`:

> A qualified class instance creation with a class body, such as `o.new Kiosk() {}`, is ignored. Its class is an inner class, which IMM-INNER does not allow to be immutable.

**Why it is sound.** `Kiosk` must be an inner class. If `Kiosk` is marked, IMM-INNER already reports it. If it is not marked, the anonymous class would be "not applicable" anyway. So ignoring these expressions misses no error. If `Kiosk` is an unmarked subtype of an immutable type, IMM-SUBCLASS or IMM-SUBINTERFACE reports `Kiosk` itself.

**Effect on the tests.** None. A test whose expected result is "no result" would only check that nothing is reported.

#### 1.12c Member classes of annotation interfaces are implicitly static

**Rule:** IMM-INNER.

**Problem.** The IMM-INNER section says member classes of interfaces are implicitly static (JLS §9.5), but doesn't mention annotation interfaces. Their member types are implicitly static too (JLS §9.6). Checked with javac 26: a class declared inside an `@interface` compiles as a static member class.

**Decision.** In the IMM-INNER section of `analyses/Immutable.md`, change "as are member classes of interfaces (JLS §9.5)" to "as are member classes of interfaces and annotation interfaces (JLS §9.5, §9.6)".

**Why.** It is a one-phrase fix, and it settles a case an implementer might otherwise get wrong.

**Effect on the tests.** In `nested/InnerSatisfied.java`, add an unmarked annotation interface that contains an `@Immutable` member class. The class is marked "IMM-INNER satisfied: a member class of an annotation interface is implicitly static (JLS §9.6)". The annotation interface itself is not marked, so IMM-ANNOTATION doesn't apply to it.

### 1.13 Lambdas and method references (also settles 4.1, 2.3 and 2.7)

Review item 1.13 points to 1.1 and to 4.1. Items 2.3 and 2.7 are about the same rule, and 1.1 makes 2.3 matter for soundness, so all three are settled here.

#### 1.13a Fix the lambda example (settles 4.1)

**Rule:** IMM-LAMBDA. Wording only.

**Problem.** The example at the start of the section on anonymous classes, lambdas and method references says `Source s = () -> state[0]++;   // error: lambda of immutable type Source`. But the implementation note and `anonymous/LambdaUsage.java` give the lambda no result, and put the error on the declaration of `Source`.

**Decision.** In that example in `analyses/Immutable.md`:

- add `// error: IMM-LAMBDA` to the line `@Immutable interface Source { int next(); }`;
- change the comment on the lambda line to `// allowed by Java: this is why Source is an error`.

**Effect on the tests.** None. The tests already put the error on the interface.

#### 1.13b Count abstract method names, not signatures (settles 2.3)

**Rule:** IMM-LAMBDA. This replaces the way 1.1 counts abstract methods.

**Problem.** Counting a functional interface's abstract methods exactly (JLS §9.8) is hard (review item 2.3). It means substituting type arguments into inherited signatures, merging override-equivalent methods, handling erasure, and matching `Object`'s public methods by resolved parameter type. Under 1.1 the count also matters for soundness: a count that comes out too high misses an error, because an interface with one real abstract method would look like it has two.

**Decision.** Count names, which can only come out too low. The rule becomes:

> Rule IMM-LAMBDA: It is an error for an immutable interface that is not `sealed` to have fewer than two *abstract method names*. An abstract method name is the name of an abstract method that the interface declares or inherits, unless the interface also declares or inherits a default method with that name, or the name is `equals`, `hashCode`, or `toString`. Abstract methods inherited from a known constant-free library interface are taken from the table in IMM-SUPERINTERFACE.

Rewrite the IMM-LAMBDA implementation note in `analyses/Immutable.md` to match:

- **Keep:** why the rule is checked at interface declarations, and the sealed exemption.
- **Replace:** the description of counting functional-interface methods, with the name count.
- **Add:** the soundness argument, and the cost.

**Why it is sound.** Methods with different names are never override-equivalent, so they can never be merged into one. So the number of abstract method names is never more than the number of abstract methods JLS §9.8 counts. Leaving out names that also have a default method, or that are names of `Object` methods, only lowers the count further. So whenever the real count is at most one, the name count is at most one too, and the interface is reported.

**Why it is simple.** It needs only the names of the abstract and default methods, collected over the interface and its superinterfaces. There are no signatures, type substitution, erasure, or resolution of `Object` parameter types. It complies with P1. With it, every rule needs only a syntax tree, a name resolver, and an index of the source types. That strengthens the review's checkability verdict (section 3), which listed signature substitution and override-equivalence as extra needs for IMM-LAMBDA.

**Cost.** Some interfaces that are not functional are reported:

- interfaces whose only abstract methods share one name, such as `visit(int)` and `visit(String)`;
- interfaces whose second abstract method has an `Object` method's name but not its signature, such as `equals(Comparer)` alongside `run()`.

Declaring a second abstract method with a different name avoids the error.

**Effect on the tests.** No existing result changes. Every current violated case still counts at most one name, and the satisfied `Range` and `Span` have two names. In `anonymous/LambdaViolated.java`, update the comments on cases whose explanation relied on signatures (`Comparer`, `Channel`, `FormalGreeter`), and add:

- `@Immutable interface Visitor { void visit(int n); void visit(String s); }`: violated, with one abstract method name. It is not a functional interface, so this is stricter than JLS §9.8.
- `@Immutable interface Contest { boolean equals(Contest other); void run(); }`: violated, with one abstract method name, because `equals` is not counted. Also stricter.
- The review's substitution case. Given `interface A<T> { void m(T t); }` and `interface B { void m(String s); }`, `@Immutable interface C extends A<String>, B {}` is violated, with one abstract method name. Here the name count gets the right answer without substituting types. `A` and `B` are unmarked source interfaces with no constants, so they are constant-safe under 1.10.

#### 1.13c List IMM-LAMBDA's positive cases (settles 2.7)

**Rule:** IMM-LAMBDA. Positive results.

**Problem.** The spec reports a positive result only where a rule defines a case, but it never lists IMM-LAMBDA's cases. The tests describe satisfied cases in five different ways.

**Decision.** After the rule in `analyses/Immutable.md`, add:

> An immutable interface that satisfies IMM-LAMBDA receives a positive result stating which case applies:
>
> - the interface is declared `sealed`
> - the interface has at least two abstract method names

**Effect on the tests.** Reword the IMM-LAMBDA satisfied comments in `anonymous/LambdaSatisfied.java` and `LambdaViolated.java` to name one of the two cases. For example, `Range` becomes "IMM-LAMBDA satisfied: the interface has at least two abstract method names, low and high". The satisfied cases with no abstract methods (`Marker`, `Defaults`, `Identity` and `Greeter`) already become violations under 1.1.

### 1.14 `this` escape and reflection/serialization

Covered. No change. The Limitations bullets "`this` escaping during construction" and "Changing final fields by other means" cover these cases, and 1.9 adds the static counterpart of `this` escape. Since 1.10 allows immutable types to implement `java.io.Serializable`, deserialization is now the most practical of these holes. The existing bullet already names it, and catching it would need analysis of method bodies such as `readObject`.

### 1.15 Fields assigned in initializers vs constructors

Covered. No change. Only finality is checked, so a blank final field assigned in a constructor or initializer is fine.

### 1.16 `transient` and `volatile`

Covered. No change. The tests cover both modifiers. A field cannot be both `volatile` and `final`, because javac rejects it.

### 1.17 Annotation placement

**Rule:** IMM-ANNOTATION and IMM-MARK. Annotating an annotation interface with `@Immutable` does not pass down to the types it annotates.

**Problem.** The rest of the item is covered: `@Target(TYPE)` and the lack of `@Repeatable` make the other placements compile errors. One point is only implied by the spec. If someone writes an annotation such as `@ValueType` and annotates it with `@Immutable`, the declaration of `@ValueType` is an IMM-ANNOTATION error. And the types annotated `@ValueType` are not immutable, because annotations on annotations don't pass down to the types they annotate. Users may expect `@ValueType` to work as a marker, as meta-annotations do in some frameworks.

**Decision.** Add this sentence to the IMM-ANNOTATION section of `analyses/Immutable.md`, after "No other rules are checked for an annotation interface":

> Annotating an annotation interface with `@Immutable` does not make the types it annotates immutable. Only `@Immutable` itself marks a type.

**Why.** It is one sentence, and it heads off a likely misunderstanding. No rule changes.

**Effect on the tests.** `annotations/AnnotationViolated.java` has `@Immutable @interface Marked`, but no type that is annotated `@Marked`. Add:

```java
// IMM-MARK not immutable: annotated with Marked, which is itself annotated
// @Immutable. That does not make the types it annotates immutable.
@Marked
class UsesMarkerAnnotation {
    // IMM-FINAL-CLASS not applicable: UsesMarkerAnnotation is not immutable
    int count;
}
```

### 1.18 `@Inherited`

Covered. No change. The spec says `@Immutable` is deliberately not `@Inherited`, and explains why.

### 1.19 How the annotation is named

**Rule:** IMM-MARK. The annotation is identified by its fully qualified name, and found through its class file when it isn't in the analyzed source.

**Problem.** The rest of the item is covered. The tests cover:

- a fully qualified name, a single-type import, and an on-demand import;
- a decoy annotation, and a same-package decoy that hides an on-demand import.

Java has no import aliases, so "imported under another name" can't happen. Member types that hide the name are settled by 1.12a. The gap: the spec doesn't say how the analyzer recognizes `io.github.aarongreenhouse.promises.Immutable` when that package is not part of the analyzed source. That is the normal case: a user's code base, or the test cases on their own, depend on the `promises` jar without containing its source. For `import io.github.aarongreenhouse.promises.*;`, the resolver even has to know that the package contains a type named `Immutable`.

**Decision.** Add this to IMM-MARK in `analyses/Immutable.md`:

> The annotation is identified by its fully qualified name, `io.github.aarongreenhouse.promises.Immutable`. It is usually not part of the analyzed source. Like any library type, its class file is used only to resolve its name (see [Scope](#scope)), and a type is marked if the annotation's name resolves to it.

**When applying.** The spec already says, in the section on the `@Immutable` annotation, that "the analyzer recognizes the annotation by its fully qualified name". So merge this text into that paragraph rather than adding it to IMM-MARK, and don't repeat the first sentence.

**Why.** It follows from P1 and from the assumption that the source compiles. Finding the annotation through its class file is name resolution. IMM-MARK compares only the resolved fully qualified name, and reads nothing from the class file. Nothing needs to be hard-coded beyond the name itself.

**Effect on the tests.** None. For the implementation phase: when the analyzer is run on the test cases, `java/src/main` should not be part of the analyzed source, so that the case where the annotation comes from the jar is the one tested. This is a decision about the test harness, not the spec.

### 1.20 Cross-package and cross-compilation-unit

Covered. No change. The `crosspackage` tests, added in PR #9, cover immutable types in `crosspackage/lib` that are extended, implemented, and used as field types from `crosspackage/app`, across several files and with marked and unmarked types in each package.

## Open

Not decided yet. These are numbered by review item, with the proposals from the discussion so far.

- **1.22 Types outside the analyzed source:** don't trust library classes marked `@Immutable`. A type outside the source is not immutable, which is the current behavior, so the spec only needs to say so.
- **4.6 Superinterface asymmetry:** settled by 1.10.
- **4.1, 2.3 and 2.7:** settled by 1.13a, 1.13b and 1.13c.
- **2.6 Ambiguous result placement:** report the results for the implicit `Object` superclass, for no superinterfaces, for IMM-LAMBDA, and for constants on the type's declaration. Record components are decided in 1.3a.
- **2.4 The meaning of a positive result and of the overall guarantee:** also decide 1.6a and 4.8 here. They all ask the spec to say that the guarantee holds only when the analysis reports no errors.
- All other review items in sections 1, 2, and 4 have no proposal yet.
