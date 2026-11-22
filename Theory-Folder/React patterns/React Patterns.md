## React Patterns----------------------

__SIR CLASS POINT------------------------------------__ 
## clean up function ??????????
* if use **addEventListener** in **useEffect()**
* only runs on dev level. not in production.
* to faster in the development cycle in React pattern

## UI return -> array element -> should not use curly braces {} in arrow function ??????????????

## Unique **key** __prop__ is must for each **child** while __iterating/loop__
    - bcz in virtual dom react will think every child as same, finding **no change**
    - unique: id, the names of the elements (eg, theme names)

## Code splitting ???????????

## Components:
# data fetching : different Component
# UI update :  different Component : Parent Component bcz it can pass the data over to children components.
**ways of modulation/ code splitting / folder structure**
* - named components or, shared components or, shared\components
* - pages\home\components\Home.jsx 
    (page wise components)
* - components\products\Productard.jsx, ProductContainer.jsx
* - shared\hooks

## React Devtools -----------

## Category List

## Sort why????
* - label is the name of that value
* - const sortOptions = [
    {
        label: "",
        value:
    }

    {
        label: "",
        value:
    }

    {
        label: "",
        value:
    }
]



# Category should not be filtered, they are in __Routes__


# useSearcParams
* - URL update
* - query

## Does URL pattern depend on backend developer???????
answer: claude URL pattern and backend developer

# Search Params
* - to see on console, have to __toString()__ ?????
* - by default object coverts to string
* - when __object__ is fircefully converted to string then o/p = **[object object]**

* - if **object** is coverted to **json** it turns innto a foprnat similar to __object like__

- * but URLS are in different form. for **url form** used: 
**new URLSearchParams(searchParams)**
- delete previous keys

# params.append() vs params.set()
* - .set() : sets totally new in URL
* - .append() : adds with existing ones in URL


## Search -------- Class record: tanstack4, tanstack 5 video -----------------------------------------------
* - after __searching__ has to to directed to __product page__ to **match with search** to different route
(ss: SEARCH ecommerce-3-REDIRECT URL to match Search- example Startech)

* - __Enter key__ : onKeyUp, e.key === "Enter"
* - to __redirect__ to serach route : **useNavigate** hook, 
                                     **navigate("url path/param")**

# Debounce React vs Debounce JS: Labib Example
# Debounce in Search : React Debounce : React Debounce Search input
* - folder preferable : **utils**
* - **useDebounce** hook

  # **placeHolderData** for holding previous data before fully loading new data
  `placeHolderData : (prev) => prev,` while fetching api 

   # multiple event can be used in **input**

   # encodedURIComponent(query) : removes any other script, symbols, functions other than a read only text" so that user cannot add any script via **search** input


## Limit, Skip:
* - __pagination__
* - limit + total page
* - Math.ceil = to round up to next full number
* - Array.from() -> forms an array from array like or iterable 
* - bcz of pagination it helps to only fetch the **data** of the __page__ the user clicking on, also helps **caching** that avoids hitting the db, server continuously. which helps **optimization**
eg. basic1:`{Array.from({ length: Math.ceil(data.total / data.limit) }).fill(1).map((v, i) => (<p>{v + i} </p>))}`
eg. basic2: better option `{Array.from({ length: Math.ceil(data.total / data.limit) }).map((_, i) => (<p key={i}> {i + 1} </p>))}`
  
eg, applying clickable event handler:
`{Array.from({ length: Math.ceil(data.total / data.limit) }).map((_, i) => (<p key={i} onClick={() => handleSkip(i)}> {i + 1} </p>))}`
  
* - __skip__: **1st page skip = 0**   
    skip + limit * page
    limit, skip, in useState(), that is why `const [skip, setSkip] = useState(0)`

* __avoid -ve input of limit:__ ` ????????? check if it works
`const [limit, setLimit] = useState(Math.max(10, 10))`
`{Array.from({ length: Math.ceil(data.total / Math.max(data.limit, 10)) }).map((_, i) => (<p key={i} onClick={() => handleSkip(i)}> {i + 1} </p>))}`

*** Also **validate on the server**. Client-side checks can be bypassed (anyone can edit the URL or call your API directly). **backend should reject negative or non-numeric limit and skip values**, which is a good use for the Zod validation you are learning.

