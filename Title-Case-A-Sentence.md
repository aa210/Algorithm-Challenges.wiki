#Instructions:
<p>Return the provided string with the first letter of each word capitalized. Make sure the rest of the word is in lower case.
<p>For example, "I'm a little tea pot" should return "I'm A Little Tea Pot".

#Solution:
    function titleCase(str) {
      var array = []; // ["I'm","a","little","tea","pot"] 
      var stringg = str.toLowerCase(); // converts string to all lower
      array = stringg.split(" "); // splits words into array
      var array2 = [];
  
      for(i=0;i<array.length;i++) {
        array[i] = array[i].charAt(0).toUpperCase() + array[i].substring(1); /* reassigns each array item(word) to its
      first character UpperCased and appends the rest of the word back on, from the second character onward.*/
     }
  
        return array.join(" "); // converts array back to string

    }

    titleCase("I'm a little tea pot");
    