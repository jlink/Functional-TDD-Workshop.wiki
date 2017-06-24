I think the [talk](https://www.youtube.com/watch?v=cxs7oLGrxQ4) mentioned in [Test-Doubles](https://github.com/jlink/Functional-TDD-Workshop/wiki/Test-Doubles-in-Functional-Programming) does a fantastic job of explaining the whys and hows of the sandwich-model, so we can skip the basics. Instead we could talk about techniques to answer the follow-up question: How to maximise the ratio of pure functions and minimise the ratio of impure functions in a functional code base?

Reasons for possible code creep in impure functions:

* Conditional side-effects
* Error-Handling in side-effects
* Inversion of control
* Easiness
* Performance optimisation
* Asynchronous workloads