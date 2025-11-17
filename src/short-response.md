# Short Responses

For this short response assignment, aim to write a response with the following qualities (your instructor will give you feedback on these areas):
- [] Addresses all parts of the prompt
- [] Accurately uses relevant technical terminology
- [] Is free of grammar and spelling mistakes (double check with grammarly!)
- [] Uses markdown to enhance readability (preview in VS Code with Command/Control + Shift + V)
- [] Is easy to comprehend

For each prompt below, write your response in the space provided. Aim to answer each prompt in 2-5 concise sentences. Make sure to preview your markdown to check how it is rendered before submitting.

## Prompt 1

In your own words, define what **inheritance** is in object-oriented programming. Then, explain what benefits it provides to developers who use it. Consider what problem it solves — what would be harder or messier without inheritance?

## Response 1

**Inheritance** in object-oriented programming is when we create sub/child classes of super/parent classes that can pass down their constructors or methods to the sub class. It's beneficial to use since it reduces the lines to be written or repeated. It allows you to group classes that are similar or related together. The problem it solves is creating new classes that you want to be able to use the same **methods** as a previous one without repeating yourself. What would be harder without inheritance is keeping track of the methods and constructors of each class created.

---

## Prompt 2

Consider these classes:

```js
class Animal {
  eat() { return "eating"; }
}

class Dog extends Animal {
  bark() { return "woof"; }
}

class Puppy extends Dog {
  play() { return "playing"; }
}

const rex = new Puppy();
```

Explain what happens when `rex.eat()` is invoked. In your answer, describe the role of **inheritance** and the **prototype chain**.

## Response 3

`rex.eat()` will return `eating` because of how the **prototype chain** works. Since `Puppy` inherits from `Dog`, and `Dog` inherits from `Animal`, by calling `.eat()` on puppy, it checks for the **method** in the `Puppy` prototype, when not found it checks the `Dog` prototype and eventually checks the `Animal` prototype where it finds the `.eat()` method and returns the proper output.

--- 

## Prompt 3

Look at these classes:

```js
class Employee {
  constructor(name, salary) {
    this.name = name;
    this.salary = salary;
  }
  getDetails() {
    return `${this.name} earns $${this.salary}`;
  }
}

class Manager extends Employee {
  constructor(name, salary, department) {
    // YOUR CODE HERE
    super(name, salary);
    this.department = department;
  }
  getDetails() {
    // YOUR CODE HERE - should include both the Employee details 
    // AND the department info
    return `${super.getDetails()} in the ${this.department} department.`
  }
}
```

Complete the `Manager` class by filling in the `constructor` and `getDetails` methods. Explain why you need to use `super` in each method and what would happen if you didn't use it.

## Response 3

You have to use `super` in the `constructor` method to tell the **subclass** to refer to the `constructor` of the parent class in this case, `Employee` in order to assign the `name` and `salary` values. You need to use `super` for the `getDetails` method because it prevents repeated lines and instead refers to the `getDetail` method of the **super class** to print out the same **string** which you can then add onto.
