##Instructions:
<p>Return an array consisting of the largest number from each provided sub-array. For simplicity, the provided array will contain exactly 4 sub-arrays.
<p>For example, <b> [[13, 27, 18, 26], [4, 5, 1, 3], [32, 35, 37, 39], [1000, 1001, 857, 1]] </b>  should return <b>[27,5,39,1001]</b>. 

##Solution:
    function largestOfFour(arr) {
      var largest = []; // create array for largest numbers
      for(i=0; i<arr.length; i++) { // for each outer array item
          arr[i]=arr[i].sort(function(a,b) { 
            return b-a; }); //sort each one from hi to lo
        largest.push(arr[i][0]); // 
    
      }
        return largest;
    }

    largestOfFour([[4, 5, 1, 3], [13, 27, 18, 26], [32, 35, 37, 39], [1000, 1001, 857, 1]]);
    
##Explanation:
<br>1. Create a new empty array for the largest numbers
<br>2. Iterate through the given array, arr(the argument).
<br>3. For each outer array item, sort each sub array from largest to smallest using <b>arr[i].sort()</b>
<br>4. Push the first item of each sub array to the new array, largest, using <b>largest.push(arr[i][0])</b>
<br>5. Return the array, largest