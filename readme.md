# C++20 Order Book

### ***Order Book implementation in C++20 (Concepts & Co-Routines)***

The primary goal of the *C++20 Order Book* is to demonstrate C++20 features. This implementation uses deque-of-deques implementation, which is optimised for O(1) executions, joining existing price-level with O(log(n)) complexity. However note that insertions of the new price-levels are O(k + log(n)), and since they are stored by value, this also means O(k) move operations. 🐁

See also our [Benthic](https://github.com/sadhbh-c0d3/benthic) project, which is full crypto-exchange implementation with built-in spot-margin capability in Rust. The order-book in that project utilises intrinsic RB-tree of vector-based deques, which results in O(log(n)) complexity of new price-level insertions, O(log(n)) for joining existing price-level, and then all executions get O(log(n)) for first match, and O(1) for following matches. 🦀

- Deque-of-deques is high-performance solution optimised for fast executions, assuming that most new orders join existing price-levels.
- RB-tree-of-vector-deques is high-performance all-round exchange solution, which runs without making any such assumptions.

Which approach is better depends on application:

- Exchange needs to handle many order insertions, and latency of execution is less important, as at the end whoever got first, gets executed first regardless of how long it takes for exchange to execute.
- Trading algorithm must be ultra-low latency as it competes with other trading algorithms.

Benthic has been optimised for high throughput, and depending on whether margin is enabled and the total number of orders in the book, which can range up to millions of orders per book, it can handle anything between 500k..50M new orders per second! and half of that executions 250k..25M per second! See the [performance](https://github.com/sadhbh-c0d3/benthic#performance) testing results on Ryzen 7900X3D with 32GB RAM.

C++20 Order Book has not been performance tested, because it was never a goal to make it high-performance solution. The goal is to demonstrate C++20 features such as concepts, co-routines, and other cool things that C++20 inherited a package from all C++ upgrades since C++98.

We're following specifically DRY principle in the design: Note how we use templates and concepts so that both sides of the order-book have single implementation, meaning that sell-side does not repeat code of the buy-side. We also applied same methodology in Benthic using Rust traits.

## Watch

Long journey from C++98 to C++20 Concepts & Coroutines on example of the Order Book implemenatation

C++20 How to:
- Make an IStream from asynchronous Generator
- Build FIX message parser using Concepts
- Enable Coroutines by policy using SFINAE

[![Watch My Video!](https://img.youtube.com/vi/3k2O3KiE_xY/0.jpg)](https://www.youtube.com/watch?v=3k2O3KiE_xY)
[![Watch My Video!](https://img.youtube.com/vi/H3C7VywxAAs/0.jpg)](https://youtu.be/H3C7VywxAAs)
[![Watch My Video!](https://img.youtube.com/vi/cAs-SMfULIs/0.jpg)](https://youtu.be/cAs-SMfULIs)
[![Watch My Video!](https://img.youtube.com/vi/NrmdNMLW5g4/0.jpg)](https://youtu.be/NrmdNMLW5g4)


## About

Order Book implementation in C++20 and a long journey from C++98.

This work can be seen as an attepmt to make paractical use of new features of C++ language.

Project created using *Dockerized C++ Code Template* from my GitHub repository [cpp-template](https://github.com/sadhbh-c0d3/cpp-template).

## Experimental Branches

- `coro-policy` - Policy, which controls whether we use co-routines or regular functions.
- `fix-order` - FIX message parser using C++20 concepts
- `generator-istream` - IStream powered by Generator co-routine

## Journey from C++98 to C++20

I wanted to show, how do I see as the user of C++, the evolution of the programming techniques from C++98 up to C++20.

I have organised commits in a specific way so that first commits show how this would be implemented in C++98, and with every
next commit we move towards C++20 concepts and co-routines.


## Architecture

The architecture is very simple and intuitive.
There is an `OrderBook` template that takes `OrderType` and `OrderBookSidePolicy` template parameters.
 
The `OrderType` needs to conform to `OrderConcept`, i.e. needs to have a price, quantity, side and type.
 
The `OrderBookSide` needs to be some implementation of the order book side, which provides two methods `add_order()` and `match_order()`.
As a result of calling `add_order()`, an order should be stored somewhere on that side of the book.

The `match_order()` is a co-routine, which should match incoming order against orders on the side of the book, and 
for every match yield an order execution information, which is a pair of matched order and quantity executed.
Additionally `match_order()` receives `ExecutionPolicy`, which may control order executions, i.e.
it may reject or reduce executed quantity. In theory user may provide asynchronous `ExecutionPolicy`.

Provided is an implementation of Price Level book side, which conforms to `PriceLevelOrderBookSideConcept`.
This means that each price levels are accessible via range between `begin()` and `end()`, and top level by `top()`.
Then each level conforms to `PriceLevelConcept`, which then allows you to iterate over orders on that level
within the range between `begin()` and `end()`, and also first order by `first()`.

We also provide `Order` template that takes `PriceType` and `QuantityType` template parameters,
which control the numeric types used for price and quantity.  There are also `PriceTraits` and `QuantityTraits`,
which provide additional flexibility. We test that solution works for `int`, `long`, and `double` as
type of each price or quantity.

## No Smart Pointers

At this stage the order book implementation acts purely as matching engine, and not as order manager,
and because of that I am not using smart pointers like `shared_ptr<>` in the `OrderQuantity`.
I decided to leave the responsibility of order management to the user. However I was considering to
add order pointer policy class that would control whether we use smart pointers or not.


## Building

1. Launch Docker container
```
    docker-compose up -d
```

2. Enter development environment within Docker container
```
    ./enter-app.sh
```

3. Configure
```
    mkdir /home/build
    cd /home/build
    cmake /home/app
```

4. Build
```
    make
```

5. Test
```
    ctest
```

6. Run App
```
    ./bin/run_app
```
