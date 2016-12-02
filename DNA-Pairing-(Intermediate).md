##Instructions:
<p>The DNA strand is missing the pairing element. Take each character, get its pair, and return the results as a 2d array.

<br>Base pairs are a pair of AT and CG. Match the missing element to the provided character.

<br>Return the provided character as the first element in each array.

<br>For example, for the input GCG, return [["G", "C"], ["C","G"],["G", "C"]]

##Solution:

    function pairElement(str) {
      var array = str.split(""); 
  
      for(i=0;i<array.length;i++) { // for each item in the array
        array.push(array.splice(0,1));  //replace the item w/ an array w/ the item inside
       } 
  
    for(j=0; j<array.length; j++) { //for each item(subarray) in the array, again (using j now)
      if (array[j][0] == "C") { //if the first subarray =["C"];
      array[j].push("G"); // add "G" to it.
    
    } else if (array[j][0] == "G") { // if G, add C...
      array[j].push("C");
    }  
      else if (array[j][0] == "A") {//if A, add T
      array[j].push("T");
    } 
      else if (array[j][0] == "T") {//if T, add A
      array[j].push("A");
    } 
      }
     return array;  

    }



    pairElement("GCG");
    
##Explanation:
<br>1. Split the string(str) into a new array, using  <b>var array = str.split(""); </b>
<br>2. Using a for loop, iterate through each item to replace the item with an array w/ the item inside.
<br>3. For each item(subarray) in the array, again (using j now), if the first subarray =["C"], add "G" to the subarray so ["C"] now becomes ["C","G"]. Do this for the rest of the pairs: T +=A; G += C; A += T. 
<br>4. Return array.
