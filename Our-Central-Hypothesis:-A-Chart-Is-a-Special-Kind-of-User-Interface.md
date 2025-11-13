One way of thinking about the main organizing principle of GoFish is that when going to solve any decision challenge in the system, we start with the assumption that UI (or document) frameworks have already solved this problem really well. We try that as our first approach and see why it does or doesn't work. This is in contrast to a design approach that thinks of charts as wholly separate things from other kinds of graphics.

## What evidence do we have?

### Prior art

- D3 selections are heavily inspired by jQuery.
- SwiftCharts is written in SwiftUI.
- Vega uses signals and modern UI frameworks uses signals (albeit a slightly different, but related kind).

### Shared design requirements

UIs and charts both need APIs for
- interaction and animation & reactivity more generally
- visual hierarchy (more common in UIs than in visualization libraries... for now)
- screen-size aware layout
- accessibility
- design systems and themes with nice colors, text, padding, etc.

### UIs and charts (and documents and diagrams and...) are examples of data-driven graphic design
All these representations are governed by similar perceptual principles like Cleveland & McGill's "elementary perceptual tasks" and Gestalt grouping principles.

Moreover, UIs and and charts aren't just any kind of graphic design, but *data-driven* graphic design. UIs (eg Amazon, Instagram, Uber) are often visualizing some databases somewhere.

## How charts are different than UIs?

The biggest differences I've found so far are that charts use data-driven sizes and positions much more heavily than UIs do. They also use coordinate transformations more often (usually polar space and map projections). Charts also depend more on bespoke layout algorithms like circle packing and treemaps. They also are often driven primarily by a single table rather than combining many tables or visualizing projections of a complex knowledge graph. Along with diagrams, charts also tend to have more overlapping components than the typical UI, for example labels and connecting shapes are much more common.

These differences require us to modify UI architectures to accommodate these extra features. In particular, we have to roll our own layout engine. We also have the mid-level API, which is optimized for single-table workflows and data-driven sizing and placement.

## Advantages of thinking of charts like UIs

UI frameworks have had a lot of time, money, and usage poured into them. They have good designs for efficient and expressive layout, reactivity, and declarative specification. Their APIs also tend to be more thoroughly developed than the typical visualization framework as a result. This means we can lean on the things UI frameworks have learned to make visualization frameworks a *lot* better.

## Does treating a chart like a UI make the system more complex?

GoFish's mid- and low-level APIs are more complex than the traditional GoG. This is by design so that the library can grow with the complexity of the user's chart. It draws more immediately from recursively extensible UI frameworks like React and SwiftUI and even from document languages like Typst than it does from the GoG on this axis. Another good instance of this philosophy from the programming languages literature is the keynote, ["Growing a Language"](https://www.youtube.com/watch?v=lw6TaiXzHAE) by Guy Steele. ([Paper version](https://www.cs.virginia.edu/~evans/cs655/readings/steele.pdf) if you like to read.)

That being said, it is still possible to write a GoG-style API as custom marks in GoFish so as of right now it doesn't seem like GoFish is any more complex for existing GoG use cases. But unlike those systems, it seems to scale much more smoothly to more complex chart types.

## The Programming Languages perspective... and the danger of the Turing tar-pit

There is a core tension in programming language design (I am including frameworks and libraries in this case, too) between designing a not-very compositional system for a narrow set of use cases and a very compositional system for a wide set of use cases. In the short term, the not-very compositional system often wins: LaTeX, React hooks & Svelte reactivity, C++, Coq, GoG. However, in the long term, if designed well, the more compositional systems tend to win: Typst, Solid signals, Rust, Lean.

This tends to be due to a kind of "closure" property. If you provide the basic functionality, some user will want just a *little* bit more and a little bit more until all of a sudden you need every kind of nesting and composition possible. If you did not design it this way from the beginning, you will Frankenstein together a somewhat compositional, somewhat recursive language. For example, React hooks have really weird rules about how they can't appear in conditionals and must be carefully memoized. On the other hand, if you design your system to be compositional from the beginning, all of that new functionality users want can be expressed in your language, because you designed it that way. For example, Solid signals can be nested anywhere and even passed as first-class values! Similarly, Typst, Rust, and Lean provide macro systems that work in harmony with their base languages, rather than having to tack on another layer of confusing, inconsistent API. And the GoG has faceting, which is not very compositional and quite limited.

These more compositional systems are hard to design without a reference not-very compositional system. I think it's pretty rare that they're built first. And that's because first you need to figure out what the real problems are and build directly towards them. The *danger* of shooting for this more compositional system is that you fall into the ["Turing tar-pit"](http://weblog.raganwald.com/2004/10/beware-of-turing-tar-pit.html).

> The danger of the tar-pit is that instead of developing a solution to a problem, you develop a tool for solving problems. And invariably, the wider the class of problems the tool can solve, the less useful it is for solving any one problem.

> In my own case, I often find myself engaging in "[bottom-up programming](http://www.paulgraham.com/progbot.html)," trying to invent the perfect programming language for expressing the program I’m trying to write. When I find myself working on language syntaxes, I realize I’m mired in tar and I need to reset.

> The Turing tar-pit's lure is that it is situated right in the centre of some of the most attractive real-estate in your imagination. Tools that solve whole classes of problems in generic ways offer the potential for vast improvements is productivity.

I do think one of the greatest risks of the GoFish project is getting stuck in the tar-pit. But I don't think that's a reason to run away. Also from the tar-pit article:

> I believe that to do really great work, you must be prepared to skirt very close to the edge of the tar-pit. Hopefully you have an iron will and can avoid disaster with ease.

**The way out of the tar-pit is to stay close to end-user problems and to build a lot of examples and standard-library functions very fast.** But this should not come at the cost of designing the language itself. Both ways of working are possible given enough time and resources. And I think the result of that will be a very magical system indeed.