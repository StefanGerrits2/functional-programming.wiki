Volledige code:
```
// IIFI
(async () => {
    let myRawResults = await runQuery(url, query);
    console.log(cleanData(myRawResults))
})();

async function runQuery(url, query){
    let response = await fetch(url+'?query='+ encodeURIComponent(query) +'&format=json');
    let json = await response.json();
    return json.results.bindings;
}

function cleanData(results) {
    for(let key in results) { // Loop over every value
        let stringWithoutFirsLetter = results[key].categoryName.value.slice(0); // Get everything except first letter
        results[key].categoryName.value = results[key].categoryName.value.charAt(0).toUpperCase() + stringWithoutFirsLetter.slice(1); // String will be first letter in uppercase + the remaining string
        results[key].categoryAmount.value = parseInt(results[key].categoryAmount.value); // The number in every string will be converted into a number
        // Delete unneeded properties from object
        delete results[key].categoryAmount.type
        delete results[key].categoryAmount.datatype
        delete results[key].categoryName.type
    }
    return results; // Return results
}
```

Per stukje code zal ik uitleggen wat er gebeurd.