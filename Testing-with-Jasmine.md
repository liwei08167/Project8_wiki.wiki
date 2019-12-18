# Testing with Jasmine

![jasmine](https://i.ibb.co/hm9Ht0f/Screen-Shot-2019-12-18-at-14-17-35.jpg)

above screenshot image is from **SpecRunner.html** in the testing folder of the app, which includes testing for visual presentation and if there's any failing tests, then we will get the error message. 

## Description
1. each dots is a test, green means success and red means failure
2. title of testing suite
3. title of testing function inside the suite
4. testing suite

## ControllerSpec.js

- **describe** blocks (testing suite): each describe block will test the micro-behaviours associated with the overall feature of the app.
- **it** : specific test title inside a testing block/suite
- **expect** : What is your expectation when "**it**" statement happens 

## Example:

```javascript 
describe("new todo", function() {
  it("should add a new todo to the model", function() {
   // TODO: write test
    setUpModel([]);
    subject.setView("");
    view.trigger("newTodo", "a new todo");
    expect(model.create).toHaveBeenCalledWith(
    "a new todo",
    jasmine.any(Function)
  );
});
```

