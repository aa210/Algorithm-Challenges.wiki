##Instructions:
<p>Compare two arrays and return a new array with any items only found in one of the two given arrays, but not both. In other words, return the symmetric difference of the two arrays.
<br> For example, <b>[1, 2, 3, 5], [1, 2, 3, 4, 5]</b> should return <b>[4].</b>


##Solution:
    function diffArray(arr1, arr2) {
       var newArr = [];
       for(var i = 0; i < arr1.length; i++) {
        for(var j = 0; j < arr2.length; j++) {
          if (arr1[i] == arr2[j]) { //if something in arr1 equals something in arr2...
             arr1[i] = false; // reassign values in both to falsy value...
            arr2[j] = false; // 
          }
        }
      }    
   
      newArr = arr1.concat(arr2); // join both arrays together
  
      return newArr.filter(Boolean); // remove falsy values from newly joined array
    }

    diffArray([1, 2, 3, 5], [1, 2, 3, 4, 5]);
    
##Explanation:
<br> 1. Create a new array, newArr.
<br> 2. Simultaneously iterate through arr1 and arr2 using two for loops in a row.
<br> 3. Use if statement to check if anything in arr1 equal arr2.
<br> 4. For each value in arr1 that equals anything in arr2, assign both of those values as false.
<br> 5. After the iteration is complete, join both arr1 and arr2 together as one array using .concat(). Assign newArr is 
<br> 6. Filter out all the falsy values using newArr.filter(Boolean).
<br> 7. Return newArr.