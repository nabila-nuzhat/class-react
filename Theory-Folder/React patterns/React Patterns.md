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