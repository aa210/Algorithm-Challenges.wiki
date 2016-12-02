##Instructions:
<p>Return the lowest index at which a value (second argument) should be inserted into an array (first argument) once it has been sorted. The returned value should be a number.
<p>For example, "getIndexToIns([10,20,30,40,50], 35);" should return 3.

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
<br>1. I add the second argument, num, to the array, the first argument.
<br>2. I sort the whole array from smallest to largest.
<br>3. I return the index of num, now that it is inside the array.
