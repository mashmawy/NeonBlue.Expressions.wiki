## **NeonBlue.Expressions: A Lightweight and Fast Expression Evaluator**

**Important Notes**
I'm always looking to improve my open-source library. If you've encountered any issues, limitations, or have suggestions for new features, please don't hesitate to share your thoughts. Your feedback is invaluable in helping me make this library even better.

## **Description** 
NeonBlue.Expressions is a .NET 8.0 C# library designed to efficiently evaluate expressions. It offers a streamlined solution for .NET developers seeking to avoid the overhead of traditional expression evaluation methods.

## **Motivation**  
Existing expression evaluation libraries often rely on intermediaries like JavaScript engines or .NET expression trees, introducing additional layers of processing. NeonBlue.Expressions aims to eliminate this overhead by providing a direct, interpreter-based approach.
Also existing expression evaluation libraries often face limitations in handling aggregate functions for large datasets. Traditional approaches iterate over each array or list separately, leading to inefficient performance.

## **Key Features**   
* **Direct Interpretation:** NeonBlue.Expressions's interpreter directly executes expressions, minimizing computational overhead.
* **Efficient Aggregate Functions:** NeonBlue.Expressions's optimized aggregation technique significantly improves performance when working with large datasets.
* **Lightweight and Fast:** Designed for performance, NeonBlue.Expressions is optimized for efficient expression evaluation.
* **.NET 8 Compatibility:** Built on the latest .NET framework, ensuring compatibility and access to modern features.
* **Ease of Use:** A straightforward API simplifies integration into .NET applications.

## **Key Use Cases for NeonBlue.Expressions**  
NeonBlue.Expressions is a versatile library that can be applied in many different scenarios, including:

- **Business Rules**: Implement dynamic decision-making logic based on custom conditions.
- **Formulas and Calculations**: Evaluate complex formulas within applications, much like a spreadsheet.
- **Data Manipulation**: Transform and calculate data using user-defined rules.
- **Pivot Tables**: Create dynamic summaries and reports from large datasets, ideal for business intelligence.
- **Scripting Languages**: Add customizable expression evaluation to your automation scripts or applications.
- **Domain-Specific Languages (DSLs)**: Define specialized languages for specific fields like finance or scientific modeling.
- **Mathematical Equations**: Evaluate advanced mathematical expressions, including statistical and trigonometric functions.
- **Scientific Simulations**: Handle physics formulas, engineering calculations, and data analysis efficiently.
- **Data Visualization**: Generate dynamic charts and graphs with values calculated from user-defined expressions.

## **Installation**

**NuGet:**

* Open your Visual Studio project.
* Right-click on the project and select "Manage NuGet Packages."
* Search for "NeonBlue.Expressions" and install the package.


**Alternatively:**
* Download the library's NuGet package from the official repository.
* Add the package to your project using the Package Manager Console or by manually adding a reference.
* Install using CLI.
```bash
   dotnet add package NeonBlue.Expressions
```


## **Expression Syntax in NeonBlue.Expressions**
NeonBlue.Expressions is designed with flexibility and ease of use in mind, offering a rich syntax that closely resembles Excel expressions. This makes it intuitive for users who are familiar with spreadsheet tools while providing the performance and versatility developers need in business applications. 
* **Operators:** The library provides support for a wide range of operators, making it suitable for complex evaluations.
* **Built-in Functions:** NeonBlue.Expressions comes packed with numerous built-in functions that cover a broad spectrum of use cases. These functions allow users to craft expressions for a variety of business and scientific needs.
* **String Literals:** Strings can be enclosed in single quotes (') directly within the expression, e.g., 'Hello World'.
* **Date Literals:** Dates can be input by wrapping them in # symbols, e.g., #2023-09-24#, making it easy to integrate date operations within expressions.
* **Custom Functions:** In addition to built-in functions, users can define their own custom functions and extend the library’s capabilities, making it an excellent choice for applications requiring a high degree of customization.

