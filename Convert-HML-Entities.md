##Instructions:
<p> Convert the characters &, <, >, " (double quote), and ' (apostrophe), in a string to their corresponding HTML entities.
<br> For example, <b> "Dolce & Gabbana"</b> should return <b>Dolce &​amp; Gabbana</b>

##Solution:

    function convertHTML(str) {
      // &colon;&rpar;
      var html =["&amp;", "&lt;", "&gt;", "&quot;", "&apos;"];
      var symbols = ["&", "<",">",'"',"'"];
  
      var word = str.split(''); //split str to array 
  
      for(i=0;i<word.length;i++) { //iterate through the array
    
        switch (word[i]) { // for each character in the array
          case symbols[0]: // if it's an "&"
            word[i] = html[0]; // make it now equal "&amp;"
            break; // and so on...
          case symbols[1]:
            word[i] = html[1];
            break;
          case symbols[2]:
            word[i] = html[2];
            break;
          case symbols[3]:
            word[i] = html[3];
            break;
          case symbols[4]:
            word[i] = html[4];
            break;
        }
      }

      word = word.join(''); // join array back to string
      return word;
    }

    convertHTML("<>");
    
##Explanation:
<p> 1. Create an array of html codes by using <b> var = html[]</b>. Type the html codes into the array.
<p> 2. Create an array of symbols by using <b> var = symbols[]</b>. Type the symbols into the array.
<p> 3. The index # of each item in the "html" array should equal the index# of the corresponding item in the "symbols" array according to the HTML entities chart found [here](https://dev.w3.org/html5/html-author/charref). Therefore,<b>html[0] = " & a m p ;" </b> and <b>symbols[0] = "&";
<p> 4. Split the function's argument, str, into an array called <b>word</b>. Now each letter of str is an item inside this new array.
<p> 5. Create a for loop to iterate through the array, word.
<p>6. Create a switch inside the for loop that will examine every item in the array, word.
<p>7. In the case of symbols[0] aka "&", replace it with html[0] aka " & a m p ;" by using <b>word[i] = html[0];</b> 
<p>8. Create a switch case for the remaining items in the symbols array.
<p>9. Join the array, word, into a string using <b> word = word.join('') </b>