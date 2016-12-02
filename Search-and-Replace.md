##Instructions:
<p> Perform a search and replace on the sentence using the arguments provided and return the new sentence.
<br> First argument is the sentence to perform the search and replace on.
<br> Second argument is the word that you will be replacing (before).
<br> Third argument is what you will be replacing the second argument with (after).

##Solution:

     function myReplace(str, before, after) {
      var arr = [];
  
      if(before.charAt(0).toUpperCase() == before.charAt(0)) {
         arr = after.split("");
         arr[0]=arr[0].toUpperCase();
         after = arr.join("");
         return str.replace(before, after) ;
      } else {
        return str.replace(before, after) ;
      }
    }

    myReplace("A quick brown fox jumped over the lazy dog", "Jumped", "leaped");

##Explanation:
<p>  1. Create New Array
<br> 2. Use If statement to check if the the first letter of "before" is capitalized. 
<br> 3. If so, split "after" into a new array, arr using <b>arr = after.split("");</b>. Each letter is an item of the array. 
<br> 4. Make the first letter uppercase using <b>arr[0]=arr[0].toUpperCase(); </b>
<br> 5. Use <b>after = arr.join("");</b> to join the word back together.
<br> 6. Replace "before" with "after" using <b> str.replace(before, after) ;</b> 
<br> 7. Else (if the the first letter of "before" is NOT capitalized.), simply replace "before" with "after" using <b> str.replace(before, after) ;</b> 



