# Test Driven Development - Discipline of writing code

1. Developer (D) got a requirement as a user story (Multiplication). Take confident small steps.
Highlight the tasks we want to perform : <b>5*2 = 10</b>
2. Write a UnitTest 

    public void testMultiplication()
    {
        Dollar five = new Dollar();
        five.times(2);
        assertEquals(10, five.amount);
    }

    <u>Output:</u>

    No Class Dollar
    No Constructor
    No method times(int)
    No field amount

    <u>Solution: From the compiler reported error list, Fix errors one at a time.</u>

   > Class Dollar
   > {
   >     int amount;
   >     Dollar(int amount)
   >     {
   >
   >    }
   >    void times(int multiplier)
   >     {
   >
   >    }
   > }

    <u>Observation: Test not success, because 0 instead of 10</u>

    ### We now have a concrete measure of failure. Better than in general we are failing.

  > Class Dollar
   > {
   >     int amount = 10;
   >     Dollar(int amount)
   >     {
   >
   >    }
   >    void times(int multiplier)
   >     {
   >
   >    }
   > }
   

   <b>Steps Derived </b>
    * Add a little test.
    * Run all tests and fail.
    * Make a little change.
    * Run the tests and succeed.
    * Refactor to remove duplication

     Class Dollar
    {
        int amount;
        Dollar(int amount)
        {
            this.amount = amount;
        }
        void times(int multiplier)
        {
           amount *=multiplier;     
        }
    }

### Now we accomplished our small task and confident our test works. We built a working code and we can prove that.

<b>References:</b>
a. [Test Driven Development by Kent Beck](https://www.amazon.com/Test-Driven-Development-Kent-Beck-ebook/dp/B095SQ9WP4)