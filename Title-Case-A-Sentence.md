##Instructions:
<p>Return the provided string with the first letter of each word capitalized. Make sure the rest of the word is in lower case.
<p>For example, "I'm a little tea pot" should return "I'm A Little Tea Pot".

##Solution:
    function titleCase(str) {
      var array = [];  
      var stringg = str.toLowerCase(); // converts string to all lower
      array = stringg.split(" "); // splits words into array
   
  
      for(i=0;i<array.length;i++) {
        array[i] = array[i].charAt(0).toUpperCase() + array[i].substring(1); 
     }
  
        return array.join(" "); // converts array back to string

    }

    titleCase("I'm a little tea pot");
    
##Explanation:
<p>1. I converted the string to all lower case.
<p>2. I create a new empty array.
<p>3.I converted the string to the empty array, separating each word. 
<p>4.I iterate through each word in the array and convert it's first character to Upper case using <b>array[i].charAt(0).toUpperCase()</b>. I append the rest of the word using <b>+ array[i].substring(1)</b>
<p>5. <b>array.join</b> converts the array back to string.