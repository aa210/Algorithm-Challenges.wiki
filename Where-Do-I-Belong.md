##Instructions:
<p>Return the lowest index at which a value (second argument) should be inserted into an array (first argument) once it has been sorted. The returned value should be a number.
<br> For example, getIndexToIns([1,2,3,4], 1.5) should return 1 because it is greater than 1 (index 0), but less than 2 (index 1).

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
<br> 1. Add second argument, num, to the first argument, arr(the array) using arr.push(num).
<br> 2. Sort arr(the array) from lowest to highest using arr.sort();
<br> 3. Return the index of where num is in the array.