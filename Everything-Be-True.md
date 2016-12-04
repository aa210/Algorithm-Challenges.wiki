##Instructions:
<p> Check if the predicate (second argument) is truthy on all elements of a collection (first argument).
<p> For example, <b> truthCheck([{"user": "Tinky-Winky", "sex": "male"}, {"user": "Dipsy", "sex": "male"}, {"user": "Laa-Laa", "sex": "female"}, {"user": "Po", "sex": "female"}], "sex")</b> should return true. 
<p> Another example: <b> truthCheck([{"single": "double"}, {"single": undefined}], "single") </b> should return false because one of the "single" keys is undefined.

##Solution:

    function truthCheck(collection, pre) {
      // Is everyone being true?
  
      var falseArray = [];
      var trueArray= [];
  
      for(i=0; i<collection.length; i++) {// iterate thru each object
        if(collection[i][pre]) { //if current object's "pre" is true
          collection[i] = true; // mark object true
      } else collection[i] = false; // else, assign it completely false
      }
  
      // now collection = an array boolean true and false values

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

