# Class Names:
Base class:
- Abstract Verifier (A.V.)

Problem Specific Setup:
- SM Verifier (SM V.)
- HR Verifier (HR V.)
- SPA-S Verifier (SPA-S V.)

Method Specification:
- Abstract Single Verifier (A.S.V.)
- Abstract Multi Verifier (A.M.V.)

# Diagram:
![image](https://github.com/user-attachments/assets/b6c37d97-53f3-4bb4-86fb-35d80944159b)

# Explanation:
A.V. provides a general description of the verification process, given a set of components. These are: a problem, instance generator and brute-force solution generator.

The purpose of the problem specific setup classes is to select a specific set of these components. For example, SM V. inherits from A.V and includes the class names: StableMarriageProblem, SMInstanceGenerator, and SMMinmaxer in its call to the superclass's constructor. The only responsibility of these classes is to define the component configuration to be used for their problem.

The purpose of the method specification classes is to create two distinct sets of verifiers: ones that use python's multiprocessing module and those that don't. The differences between the two are simply about making the former kind thread-safe. These classes are responsible for defining how each trial is run and how results are stored.

The remaining six classes are hybrid children of A.V. that pair a some problem setup with some method. All possible pairs are created, as shown by the above diagram. Their only responsibility other than this is to define a way to display the results of the verification process. This is because it depends both on the choice of method and problem.