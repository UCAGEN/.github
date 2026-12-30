<p align="center">
  <img src="https://raw.githubusercontent.com/UCAGEN/.github/main/profile/banner.svg" width="100%" alt="UCAGEN — Unified Client Architecture Generator. AI helps specify the application. UCAGEN generates its architecture. AI implements and tests the logic.">
</p>

# The Era of Autonomous Client Application Development Is Coming

**AI can write the code. Who decides the architecture?**

We believe that decision belongs to the architect. UCAGEN turns a specification of views and operations into a working application skeleton. The architect defines the rules once. Every generated client follows them.

[Explore UCAGEN](https://www.ucagen.com/) · [Read the documentation](https://www.ucagen.com/documentation) · [See the source code](#explore-the-templates) · [Banking Manager](https://github.com/UCAGEN/banking-manager)

## The UCAGEN Manifesto

Imagine a bank replacing its desktop application with a web client. The buttons will change. The rules for approving a transfer should survive the move. Why should a new interface force a team to rediscover where validation happens, who asks for confirmation, or what happens when the user cancels?

We started working on that question long before generative AI. Autonomous development makes the answer urgent. Give an agent a hundred operations to implement and a hundred opportunities to invent a different control flow. Now ask a second agent to maintain the result.

**Our proposal is an architectural invariant.** Define the execution protocol once, generate it for each platform, and make every implementation answer to the same tests.

1. **Give every operation a contract.** An **atom** represents one complete operation. It defines what to validate, when to ask for confirmation, what to execute and how to deliver the result.
2. **Keep the framework at the boundary.** A **binder** connects a platform event to an atom. A click in Swing and a tap on Android can initiate the same operation.
3. **Make architecture reproducible.** Generate the application structure from a specification. A developer joining the project should be able to predict where the next operation lives.
4. **Make the atom the unit of autonomous development.** Each atom has a clearly defined scope of responsibility, its own lifecycle and explicit criteria for correctness. A dedicated AI agent can implement and test the atom without making architectural decisions or changing the structure of the application.

**AI has autonomy within each operation. The architecture remains invariant.**

## Before AI, after AI

Before generative AI, the payoff was already clear. Teams could change UI frameworks, test application logic independently and carry their architectural knowledge from one project to the next.

With AI, the same invariant gives autonomous agents a precise division of work.

| Stage | Responsibility | Deliverable |
| --- | --- | --- |
| **AI pre-processing** | Work through requirements with the architect. Identify views, operations, failure cases and acceptance criteria. | A reviewed specification |
| **Deterministic generation** | UCAGEN generates the binders, execution infrastructure and implementation points for the target platforms. | A runnable application skeleton |
| **AI post-processing** | Implement business rules, refine the UI and run tests against the agreed criteria. | An implementation the team can verify |

**The same architecture works when a human writes every line of business logic.** That is what makes it useful when an agent writes those lines instead.

[Banking workspace case study](https://www.ucagen.com/case-banking-manager) · [Vector editor case study](https://www.ucagen.com/case-vector-editor)

## Banking Manager

[Banking Manager](https://github.com/UCAGEN/banking-manager) is a JavaFX retail banking demo built with UCAGEN and AI. Its 30 views and 258 operations use the same view and binder contract as the employee directory example.

What happens if a transfer succeeds but the reply never arrives? Follow the operation from the confirmation dialog to the command journal, then see how the client checks the result without sending the transfer again.

[Run the demo](https://github.com/UCAGEN/banking-manager#run-the-demo) · [From CRUD to Banking Manager](https://github.com/UCAGEN/banking-manager#from-crud-to-banking-manager) · [Trace a transfer](https://github.com/UCAGEN/banking-manager#trace-a-transfer)

## Follow one operation across platforms

Open the employee directory examples and trace **Add Person** from the UI event to the result. Compare the binders, then read the tests. Where does an invalid request stop? What happens if the user declines confirmation?

| Client | Event binding | Test |
| --- | --- | --- |
| Swing | [BinderAddPerson.java](https://github.com/UCAGEN/java-desktop/blob/main/VBCM.Swing/src/main/java/controllers/atoms/BinderAddPerson.java) | [SwingAddPersonTest](https://github.com/UCAGEN/java-desktop/blob/main/VBCM.Tests/src/test/java/swing/SwingAddPersonTest.java) |
| JavaFX | [BinderAddPerson.java](https://github.com/UCAGEN/java-desktop/blob/main/VBCM.JavaFX/src/main/java/controllers/atoms/BinderAddPerson.java) | [FxAddPersonTest](https://github.com/UCAGEN/java-desktop/blob/main/VBCM.Tests/src/test/java/fx/FxAddPersonTest.java) |
| Android | [BinderAddPerson.java](https://github.com/UCAGEN/java-android/blob/main/app/src/main/java/controllers/atoms/BinderAddPerson.java) | [AddPersonTest](https://github.com/UCAGEN/java-android/blob/main/app/src/test/java/com/infrastructure/hrmanager/AddPersonTest.java) |
| .NET Desktop | [BinderAddPerson.cs](https://github.com/UCAGEN/net-desktop/blob/main/VBCM.Core/Binders/Atoms/Custom/BinderAddPerson.cs) | [WPF](https://github.com/UCAGEN/net-desktop/blob/main/VBCM.Tests/WPF/WpfAddPersonAtomTest.cs) · [Avalonia](https://github.com/UCAGEN/net-desktop/blob/main/VBCM.Tests/Avalonia/AvaloniaAddPersonAtomTest.cs) |

## Explore the templates

**One architecture across nine client platforms.** Links lead to the implementations currently published on GitHub.

| Language | Platforms and frameworks |
| --- | --- |
| Java | [Swing and JavaFX](https://github.com/UCAGEN/java-desktop) · [Android](https://github.com/UCAGEN/java-android) |
| C# | [Windows Desktop (WinForms, WPF, UWP)](https://github.com/UCAGEN/net-desktop) · [Avalonia](https://github.com/UCAGEN/net-desktop) |
| C# | Unity |
| TypeScript | Web |
| Swift | macOS · iOS |

## License and published patent applications

[UCAGEN Community License v1.1](https://github.com/UCAGEN/java-desktop/blob/main/LICENSE.md) · [US 2026/0386772 A1](https://patents.justia.com/patent/20260386772) · [PCT WO 2026/254874](https://patentscope.wipo.int/search/en/WO2026254874)
