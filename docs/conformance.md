# Conformance

This page documents the conformance of the Kotlin FHIR Workflow library against the official HL7
FHIR specifications it implements and against published test cases. The library targets
**FHIR R4 (v4.0.1)**. `PlanDefinition/$apply` is measured against the
[FHIR R4 PlanDefinition $apply operation](https://hl7.org/fhir/R4/plandefinition-operation-apply.html).
How expressions are evaluated, and why FHIRPath is the language implemented, is explained in
[Expression support](expression-support.md).

## Table of Contents

- [Status legend](#status-legend)
- [Operations](#operations)
- [PlanDefinition $apply](#plandefinition-apply)
  - [Operation parameters](#operation-parameters)
  - [Action elements](#action-elements)
  - [Request resources from ActivityDefinition](#request-resources-from-activitydefinition)
  - [Expression languages](#expression-languages)
- [Platform support](#platform-support)
- [Test conformance](#test-conformance)
  - [WHO's PlanDefinitions as published](#whos-plandefinitions-as-published)
  - [With CQL evaluated by the test](#with-cql-evaluated-by-the-test)

## Status legend

- ✅ Fully supported and conforms to the specification.
- ⚠️ Partially implemented or diverges from the specification. See *Notes*.
- ❌ Unimplemented.

## Operations

Entry point is
[`FhirOperator.kt`](../workflow/src/commonMain/kotlin/dev/ohs/fhir/workflow/FhirOperator.kt).

| Operation                    | Specification                                                                              | Code                  | Status | Notes                                                    |
|:-----------------------------|:-------------------------------------------------------------------------------------------|:----------------------|:-------|:---------------------------------------------------------|
| `PlanDefinition/$apply`      | [$apply](https://hl7.org/fhir/R4/plandefinition-operation-apply.html)                      | `generateCarePlan`    | ⚠️     | See [PlanDefinition $apply](#plandefinition-apply).      |
| `ActivityDefinition/$apply`  | [$apply](https://hl7.org/fhir/R4/activitydefinition-operation-apply.html)                  |                       | ❌      | Not offered as an operation. An ActivityDefinition is applied only as the `definition` of a PlanDefinition action. |
| `Measure/$evaluate-measure`  | [$evaluate-measure](https://hl7.org/fhir/R4/measure-operation-evaluate-measure.html)       | `evaluateMeasure`     | ❌      | Throws `NotImplementedError`; requires CQL.              |
| `Library/$evaluate`          |                                                                                            | `evaluateLibrary`     | ❌      | Throws `NotImplementedError`; requires CQL.              |

## PlanDefinition $apply

Processing is in
[`PlanDefinitionProcessor.kt`](../workflow/src/commonMain/kotlin/dev/ohs/fhir/workflow/processor/PlanDefinitionProcessor.kt).
The result is a `CarePlan`. Its `contained` resources are a `RequestGroup` and one request resource
for each applicable action whose `definition` is an `ActivityDefinition`.

### Operation parameters

| Parameter         | Specification                                                         | Status | Notes                                                                 |
|:------------------|:----------------------------------------------------------------------|:-------|:----------------------------------------------------------------------|
| `planDefinition`  | [$apply](https://hl7.org/fhir/R4/plandefinition-operation-apply.html) | ✅      | A `PlanDefinition`, or its canonical URL resolved by the `CanonicalResolver`. |
| `subject`         | [$apply](https://hl7.org/fhir/R4/plandefinition-operation-apply.html) | ⚠️     | One subject resource; the specification allows `1..*`.               |
| `encounter`       | [$apply](https://hl7.org/fhir/R4/plandefinition-operation-apply.html) | ❌      |                                                                       |
| `practitioner`    | [$apply](https://hl7.org/fhir/R4/plandefinition-operation-apply.html) | ❌      |                                                                       |
| `organization`    | [$apply](https://hl7.org/fhir/R4/plandefinition-operation-apply.html) | ❌      |                                                                       |
| `userType`, `userLanguage`, `userTaskContext`, `setting`, `settingContext` | [$apply](https://hl7.org/fhir/R4/plandefinition-operation-apply.html) | ❌ |  |

`generateCarePlan` also takes `variables`, the named values that FHIRPath expressions read (see
[Expression support](expression-support.md)), and `today`. Neither is an `$apply` parameter.

### Action elements

| Element                  | Specification                                                                 | Status | Notes                                                                                     |
|:-------------------------|:------------------------------------------------------------------------------|:-------|:------------------------------------------------------------------------------------------|
| `action.condition`       | [PlanDefinition](https://hl7.org/fhir/R4/plandefinition.html)                 | ⚠️     | Conditions of kind `applicability` only; `start` and `stop` are not evaluated.            |
| `action.relatedAction`   | [PlanDefinition](https://hl7.org/fhir/R4/plandefinition.html)                 | ⚠️     | Applied as a prerequisite among sibling actions; `relationship` is not read.              |
| `action.definition`      | [PlanDefinition](https://hl7.org/fhir/R4/plandefinition.html)                 | ⚠️     | A canonical to an `ActivityDefinition`; other definitions produce no request.             |
| `action.dynamicValue`    | [PlanDefinition](https://hl7.org/fhir/R4/plandefinition.html)                 | ⚠️     | A path needs explicit list indices and concrete choice names ([#9](https://github.com/ohs-foundation/kotlin-fhir-workflow/issues/9)); an empty result throws ([#13](https://github.com/ohs-foundation/kotlin-fhir-workflow/issues/13)). See [Expression support](expression-support.md#3-this-implementation). |
| `action.action`          | [PlanDefinition](https://hl7.org/fhir/R4/plandefinition.html)                 | ✅      | Nested actions become nested `RequestGroup.action`.                                       |
| `action.id`, `action.title`, `action.description`, `action.extension` | [PlanDefinition](https://hl7.org/fhir/R4/plandefinition.html) | ✅ | Copied to the `RequestGroup.action`. The title falls back to the `ActivityDefinition`'s. |
| any other action element | [PlanDefinition](https://hl7.org/fhir/R4/plandefinition.html)                 | ❌      | Not read; among them `trigger`, `timing[x]`, `participant`, `type`, the five `…Behavior` elements and `transform`. |

### Request resources from ActivityDefinition

The specification describes this step under
[Applying an ActivityDefinition](https://hl7.org/fhir/R4/activitydefinition.html#12.17.3.3).

| `ActivityDefinition.kind`  | Request resource        | Status | Notes                                                                                  |
|:---------------------------|:------------------------|:-------|:---------------------------------------------------------------------------------------|
| `MedicationRequest`        | `MedicationRequest`     | ⚠️     | Copies `profile` (to `meta.profile`), `priority`, `product` (`code` when there is no `product`) and `dosage`. |
| `ServiceRequest`           | `ServiceRequest`        | ⚠️     | Copies `profile` and `code`.                                                           |
| `CommunicationRequest`     | `CommunicationRequest`  | ⚠️     | Copies `profile`.                                                                      |
| any other                  | `Task`                  | ⚠️     | Copies `profile` and `code`; `description` is the action's, else the ActivityDefinition's. |

Each is ⚠️ because only some of the ActivityDefinition's elements are copied. For every kind:

- The request's `status` is `active` (`requested` for a Task). Its `intent` is `proposal` (R4's
  CommunicationRequest has no `intent`); `ActivityDefinition.intent` is not read.
- The request's id is the action's id, else the ActivityDefinition's. Two actions without an id that
  use one ActivityDefinition give two requests the same id
  ([#10](https://github.com/ohs-foundation/kotlin-fhir-workflow/issues/10)).
- No other ActivityDefinition element is copied to the request, among them `doNotPerform`
  ([#12](https://github.com/ohs-foundation/kotlin-fhir-workflow/issues/12)), `timing[x]`, `quantity`
  and `transform`.
- The ActivityDefinition's `dynamicValue`s are applied, then the action's.

### Expression languages

`PlanDefinitionProcessor.kt` reads `Expression.language`;
[`ExpressionEvaluatorRouter.kt`](../workflow/src/commonMain/kotlin/dev/ohs/fhir/workflow/expression/ExpressionEvaluatorRouter.kt)
hands the expression to the evaluator for that language.

| Language                   | Specification                                                                    | Status | Notes                                                                                              |
|:---------------------------|:---------------------------------------------------------------------------------|:-------|:---------------------------------------------------------------------------------------------------|
| `text/fhirpath`            | [Expression](https://hl7.org/fhir/R4/metadatatypes.html#Expression)              | ✅      | Evaluated with kotlin-fhirpath.                                                                    |
| `text/cql`                 | [Expression](https://hl7.org/fhir/R4/metadatatypes.html#Expression)              | ⚠️     | Not evaluated by the library. The expression goes to the router's `elm` evaluator, whose default, `ElmExpressionEvaluator`, throws `NotImplementedError`; a caller can pass an `ExpressionEvaluator` of its own in its place. |
| `text/cql-identifier`      | [ExpressionLanguage (R5)](https://hl7.org/fhir/R5/valueset-expression-language.html) | ❌  | Rejected: "Unsupported expression language". The code is not in R4's value set.                    |
| `text/cql-expression`      | [ExpressionLanguage (R5)](https://hl7.org/fhir/R5/valueset-expression-language.html) | ❌  | As `text/cql-identifier`.                                                                          |
| `application/x-fhir-query` | [Expression](https://hl7.org/fhir/R4/metadatatypes.html#Expression)              | ❌      | Rejected: "Unsupported expression language".                                                       |

## Platform support

| Feature                               | Android | Desktop (JVM) | iOS | wasmJs | Notes                                                    |
|:--------------------------------------|:--------|:--------------|:----|:-------|:---------------------------------------------------------|
| `PlanDefinition/$apply` with FHIRPath | ✅       | ✅             | ✅   | ✅      |                                                          |
| Tests executed in CI                  |         | ✅             | ✅   | ✅      | CI runs the library's tests on desktop, the iOS simulator and wasmJs. On Android it runs the demo's unit tests. |

## Test conformance

WHO's [SMART Guidelines for immunizations](https://github.com/WorldHealthOrganization/smart-immunizations)
include test cases for their PlanDefinitions, under `input/testing/features/plandefinition`. Each
test case has a patient's bundle, a date to take as today, and what `PlanDefinition/$apply` should
return: the number of resources contained in the CarePlan and, for some PlanDefinitions, the text of
a CommunicationRequest. The results below are for:

- release [v1.0.0](https://github.com/WorldHealthOrganization/smart-immunizations/releases/tag/v1.0.0)
  (commit 8dd61d6934a176793824528391bc2328ebc771f2), which has 1,021 test cases over 138
  PlanDefinitions;
- the package `smart.who.int.immunizations` 1.0.0 from packages.fhir.org, which holds those
  PlanDefinitions.

The test that runs them is not in this repository. It is
[`WhoImmunizationsConformanceTest`](https://github.com/dhes/kotlin-fhir-workflow/blob/a2dbb366eb0c4059bca9c2848e85e4a50a35c7d4/workflow/src/desktopTest/kotlin/dev/ohs/fhir/workflow/conformance/WhoImmunizationsConformanceTest.kt),
on the branch `conformance` of the fork dhes/kotlin-fhir-workflow. That branch adds the test, the
code the test needs to evaluate CQL, and cqframework's CQL compiler and engine as dependencies of
the desktop tests. `workflow/src/commonMain` is the same there as on `main` at 214c56d. WHO's files
are not in the fork either: the test reads them from the paths in `WHO_IMMUNIZATIONS_FEATURES` and
`WHO_IMMUNIZATIONS_PACKAGE`, and passes without running anything when those are not set.

```shell
WHO=/an/empty/directory
git clone --depth 1 --branch v1.0.0 https://github.com/WorldHealthOrganization/smart-immunizations.git "$WHO/smart-immunizations"
mkdir -p "$WHO/package" && curl -sL https://packages.fhir.org/smart.who.int.immunizations/1.0.0 | tar -xz -C "$WHO/package"

git clone https://github.com/dhes/kotlin-fhir-workflow.git && cd kotlin-fhir-workflow
git checkout a2dbb366eb0c4059bca9c2848e85e4a50a35c7d4
WHO_IMMUNIZATIONS_FEATURES="$WHO/smart-immunizations/input/testing/features/plandefinition" \
WHO_IMMUNIZATIONS_PACKAGE="$WHO/package/package" \
  ./gradlew :workflow:desktopTest --tests '*WhoImmunizationsConformanceTest*' --rerun
```

The class has two tests, and a table below for each. Both ran on the JVM (desktop) on 2026-11-29.
A test case passes when the number of contained resources and the text are what WHO's test case
expects. The root cause column says why a test case does not pass:

- **Implementation:** something this library does, or does not do.
- **Test:** the test case's own files.
- **Not established:** not yet known.

### WHO's PlanDefinitions as published

The first test, `planDefinitionApply`, applies WHO's PlanDefinitions as they are in the package.

| Test cases                                   | Count | Root cause     | Tracking issue / PR | Note                                                                                                                                  |
|:---------------------------------------------|------:|:---------------|:--------------------|:--------------------------------------------------------------------------------------------------------------------------------------|
| All but one                                  | 1,020 | Implementation |                     | "Unsupported expression language: text/cql-identifier". WHO's applicability conditions are in that language (see [Expression languages](#expression-languages)). |
| `IMMZD5DTTyphoidContraindications/Typhoid41.1` |     1 | Test           |                     | The test case's bundle is not read.                                                                                                   |

### With CQL evaluated by the test

The second test, `planDefinitionApplyWithCqlLanguage`, shows how far the same test cases get once
CQL is evaluated. It does two things the library does not do by itself:

- It changes the `language` of WHO's `text/cql-identifier` and `text/cql-expression` expressions to
  `text/cql` before applying a PlanDefinition, so that `$apply` passes them on.
- It gives `ExpressionEvaluatorRouter` an `elm` evaluator that evaluates them with cqframework's CQL
  engine (`org.cqframework:engine` 5.7.0), over the package's libraries and value sets.

| Test cases                                   | Count | Root cause      | Tracking issue / PR                                                       | Note                                                                                                                  |
|:---------------------------------------------|------:|:----------------|:--------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------|
| Pass                                         |    70 |                 |                                                                           |                                                                                                                       |
| dynamicValue path `category.coding`          |   721 | Implementation  | [#9](https://github.com/ohs-foundation/kotlin-fhir-workflow/issues/9)     | The value is written as an object where `category` is a list, and `$apply` throws when it reads the request back.     |
| dynamicValue path `medication`               |   226 | Implementation  | [#9](https://github.com/ohs-foundation/kotlin-fhir-workflow/issues/9)     | `medication` is written as it is, where the request has the choice element `medicationCodeableConcept`, and `$apply` throws when it reads the request back. |
| `IMMZD18SPneumococcal2DosesWithBoosterDose/` `Pneumococcal14.4`, `21.4`, `22.4` | 3 | Not established |       | One contained resource where WHO's test case expects two.                                                             |
| `IMMZD5DTTyphoidContraindications/Typhoid41.1` |     1 | Test            |                                                                           | As above.                                                                                                             |

WHO's test cases look at the number of contained resources and at the text, so they do not detect
what [#10](https://github.com/ohs-foundation/kotlin-fhir-workflow/issues/10) and
[#12](https://github.com/ohs-foundation/kotlin-fhir-workflow/issues/12) describe. Those, and
[#13](https://github.com/ohs-foundation/kotlin-fhir-workflow/issues/13), are noted under
[PlanDefinition $apply](#plandefinition-apply) above.
