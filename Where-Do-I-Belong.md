##Instructions:
<p>Return the lowest index at which a value (second argument) should be inserted into an array (first argument) once it has been sorted. The returned value should be a number.

##Solution:
    function getIndexToIns(arr, num) {

      arr.push(num);
  
      arr.sort(function(a,b) {
          return a-b;
      });
      return arr.indexOf(num);
    }

    getIndexToIns([10,20,30,40,50], 35);
    
##Explanation:
<br>1. Create a new empty array for the largest numbers