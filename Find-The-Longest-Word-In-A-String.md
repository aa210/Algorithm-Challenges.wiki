##Instructions:
<p>Return the length of the longest word in the provided sentence. The answer should be a number.
<p>For example, "The quick brown fox jumped over the lazy dog" should return "6", because the longest word is "jumped", which has 6 characters.

##Solution:
    function findLongestWord(str) {
      var array = [];
       array = str.split(" "); // split string and apply it to array
  
       var longest = array.sort(function(a,b) { // will sort array
         return b.length - a.length; // from biggest to smallest
       });
      return longest[0].length; // return length of first item.
    }

    findLongestWord("The quick brown fox jumped over the lazy dog");
    
##Explanation:
<p>2. I create a new empty array.
<p>3.I converted the string to the empty array, separating each word. 
<p>4.I sort the array items from largest to smallest using <b> array.sort()</b>
<p>5. Return the length of the first item using <b>longest[0].length</b>
