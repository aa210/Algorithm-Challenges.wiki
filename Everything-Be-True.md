##Instructions:
<p> Check if the predicate (second argument) is truthy on all elements of a collection (first argument).
<p> For example, <b> truthCheck([{"user": "Tinky-Winky", "sex": "male"}, {"user": "Dipsy", "sex": "male"}, {"user": "Laa-Laa", "sex": "female"}, {"user": "Po", "sex": "female"}], "sex")</b> should return true. 
<p> Another example: <b> truthCheck([{"single": "double"}, {"single": undefined}], "single") </b> should return false because one of the "single" keys is undefined.

##Solution:

    function truthCheck(collection, pre) {
      // Is everyone being true?
  
      var falseArray = [];
      var trueArray= [];
  
      for(i=0; i<collection.length; i++) {
        if(collection[i][pre]) { 
          collection[i] = true; 
      } else collection[i] = false; 
      }
  

    for(j=0;j<collection.length; j++) { // iterate through collecion
      if(collection[j] === false) { //if current item = false;
        pre = false; 
        break; // falsify pre and break to return
      } else pre = true; // if no false, pre = true;
    }
      return pre; 
    }

    truthCheck([{"user": "Tinky-Winky", "sex": "male"}, {"user": "Dipsy"}, {"user": "Laa-Laa", "sex": "female"}, {"user": "Po", "sex": "female"}], "sex"); 


##Explanation:
<p>1. Create an empty "falseArray" and an empty "trueArray"
<p>2. Create a for loop to iterate through each item of the function's first argument, collection.
<p>3. If current object's "pre" (the second argument of the outer function) is true, reassign the entire object to true using <b> collection[i] = true;</b>.
<p>4. Else, If the current object's pre is false, reassign the entire object to false using <b> collection[i] = false;</b>.
<p>5. Now the whole collection should be replaced with an array of true and false values.
<p>6. Create a new for loop to iterate through the updated collection.
<p>7. If the current item is false, falsify "pre" and break to the return, which will return the value of pre, false.
<p>8. Else, assign pre as true and return the value of pre, true.
