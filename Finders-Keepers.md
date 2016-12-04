##Instructions:
<p> Create a function that looks through an array (first argument) and returns the first element in the array that passes a truth test (second argument).
<p> For example, <b> findElement([1, 3, 5, 8, 9, 10], function(num) { return num % 2 === 0; }) </b> should return 8

##Solution:

    function findElement(arr, func) {
      var truetest = []; 
      for(i=0;i<arr.length;i++) { 
      var num = arr[i]; 
      if(func(num) === true) { 
        truetest.push(num); 
      }
    }
    var answer = truetest[0];  // answer = first true value
     return answer;
    }


    findElement([1, 2, 3, 4], function(num){ return num % 2 === 0; });


##Explanation:
<p> 1. Create a new array for true values called "truetest".
<p> 2. Use a for loop to iterate through each item in the function's first argument, arr
<p> 3. For each item in the arr, assign the item to a new variable "num".
<p> 4. If the second argument in the function, func, is true when num is an argument of func, add that number to the "truetest" array.
<p> 5. Create a new array, "answer" that will be equal to the first item that's been added to the "truetest" array. This is the first element that passes the truth test.
