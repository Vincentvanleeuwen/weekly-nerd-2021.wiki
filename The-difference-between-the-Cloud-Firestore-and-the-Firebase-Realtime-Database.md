Firebase has two kinds of databases for us, the Firestore and the Realtime Database. But what really is the difference between these two databases? Are there big differences between the two? is one faster? 

So many questions. Lets start by checking out the Realtime Database. 

## Realtime Database

The Realtime Database is a NoSQL cloud database. They store data as JSON and send the data to all the connected clients in real time by using data synchronization.

You can use basic querying up to a couple of GBs with real-time changes. 

The data model is consistent of a JSON tree. It's easy to use, even for people without much understanding of databases.

It also offers basic offline queries on local data. Meaning while you have no internet, Firebase will still be sending events to the client.

With the real-time database its possible to run multiple databases on a single Firebase project.

In short, the Realtime database is quite reliable for prototyping, but if you want to produce a big database, the Realtime database is not the way to go

## Cloud Firestore

The Cloud Firestore is the newer database made by Firebase. This database is supposed to be more flexible, more scalable and faster. Just like the Realtime database the Cloud Firestore is a NoSQL cloud database. You can use it for both server and client side code.

With the Firestore it's also possible to use other Google Cloud products such as Cloud Functions.

Instead of using JSON Trees the Cloud Firestore collects data into documents, which then can be organized into collections. This gives developers the possibility to create more complex database structures than that you can with the Realtime database

It's common to use advanced querying techniques in the Firestore. You can chain filters, or combine filters and sorting options. The querying performance is based on your size of the result set, not your data set.

The Firestore can handle up to hundreds of TBs of data. This makes it a more much more powerful database than the Realtime database. It stores your data in different regions of the world to ensure scalability and reliability.

## Writing to the Database

### Realtime Database

To add a new object into our Realtime database we start by getting the specific reference from the database, lets say we want a reference (column) about fruits.

```jsx
const foodRef = firebase.database().ref('/fruits')
```

Now we can either use the set() function to replace everything inside /food, or use the update() function to update the content within. You can also use push() to push an item with a unique ID.

```jsx
// ### RealtimeDB ###

const fruitRef = firebase.database().ref('/fruits')

// Replace /fruit with new content
fruitRef.set({
	type: 'Banana'
})

// Update /fruit with new content
fruitRef.update({ 
	type: 'Apple' 
})

// Push an item into /fruit with a unique ID
fruitRef.push({ 
	type: 'Strawberry'
})

```

### Cloud Firestore

The Cloud Firestore doesn't work with references, instead they have collections. Create a collection as such.

```jsx
const fruitCol = db.collection('fruits')
```

The Cloud Firestore works asynchronously, so the code will be a little different from the Realtime Database.

```jsx
const fruitCol = db.collection('fruits')

// Add a document with a unique ID
fruitCol.add({
	type: 'Banana'
})
// Logs the id of the new document
.then(documentRef => console.log(documentRef.id))
// Logs an error in the console if it exists
.catch(err => console.log(err))
```

You can also overwrite things:

```jsx
fruitCol.doc('Banana').set({
	type: 'Apple'
})
.then(() => console.log('Replaced the fruit!')
.catch(err => console.log(err))
```

Data can also be merged instead of overwritten by simply adding a merge: true as the second argument of the set() function. If the document doesn't exist, it creates a new one.

```jsx
fruitCol.doc('Banana').set({
	color: 'Yellow'
}, { merge: true })
.then(() => console.log('Merged the fruit!')
.catch(err => console.log(err))
```

If you use update() it will fail if the document doesn't exist.

```jsx
fruitCol.doc('Banana').update({
	type: 'Banana',
	color: 'Yellow',
	// You can also update nested items like so
	"nested.item": "Banono"
})
.then(() => console.log('Merged the fruit!')
.catch(err => console.log(err))
```

## Reading the Database

### Realtime Database

To read data in the Realtime database, we can use our reference we made earlier to read out of.

```jsx
const fruitRef = firebase.database().ref('/fruits')

// .on() listens for changes constantly
fruitRef.on('value', (snap) => {
	console.log(snap.val()) // Logs a JSON tree of /fruits!
})
```

If you want the database to just read out the data once we can make use of the get() function.

```jsx
const fruitRef = firebase.database().ref('/fruits')

fruitRef.get().then((snap) => {
	console.log(snap.val()) // Logs a JSON tree of /fruits!
}).catch(err => console.log(err))
```

You can also get your data back immediately, without needing many frequent changes in that reference like this:

```jsx
const fruitRef = firebase.database().ref('/fruits')

fruitRef.once('value').then((snap) => {
	console.log(snap.val()) // Logs a JSON tree of /fruits!
}).catch(err => console.log(err))
```

### Cloud Firestore

In the Firestore we can also use the collection we created beforehand

```jsx
const fruitCol = db.collection('fruits')
```

The only difference with the Firestore and the Realtime database notation is that they no longer use snap.val , instead they use doc.data.

```jsx
const fruitCol = db.collection('fruits')

fruitCol.get().then((doc) => {
	console.log(doc.data()) // Logs a JSON tree of /fruits!
}).catch(err => console.log(err))
```

To listen for changes actively we can now use the new function onSnapshot().

```jsx
const fruitCol = db.collection('fruits')

fruitCol.onSnapshot((doc) => {
  // You can also check if the document has local changes that haven't been written to the server yet.
	var source = doc.metadata.hasPendingWrites ? 'Local' : 'Server'
	console.log(source, " data: ", doc.data())
})
```

I hope you learnt a little about the differences between the Cloud Firestore and the Realtime Database. Thanks for the read!