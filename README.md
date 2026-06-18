const promise = new Promise((resolve, reject) => {
  let success = true;
  if (success) {
    resolve("Data received!");
  } else {
    reject("Error occurred!");
  }
});

promise
  .then(result => console.log(result))   // "Data received!"
  .catch(error => console.log(error));   // if failed
