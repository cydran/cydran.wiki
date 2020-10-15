# <a href="https://github.com/cydran/cydran" target="_new" id="top">Cydran</a>
An unobtrusive Javascript presentation framework.

## Heads-Up
> <img src="./img/recipie.svg" width="18" style="background-color: #fff"> A "recipie" icon indicates a link to more expansive or recipie-based approaches to various Cydran principles or concepts.  Code examples in this documentation are based in <a href="https://www.typescriptlang.org" target="_new">Typescript</a> and pure Javascript - version <a href="https://en.wikipedia.org/wiki/ECMAScript#5th_Edition" target="_new">ES5</a> or more current.  There are uses of terminology common to web development - such as DOM (document object model) - included in this documentation and is assumed to be understood.  Such term definitions not explictly defined are easility available from many online/public sources.

## Introduction
> Cydran is a Mvvm-style component library for simple or complex web applications run in client-side browsers.  It is not a server API; rather as indicated, a presentation framework. The Cydran API is delineated into a few high-level concepts supporting various areas of application functionality:
		
* [components](#concept-component)
* [modules](#concept-module)
* [stage](#concept-stage)
* [messaging](#concept-pubsub)
* [mediators](#concept-elemmed)
* [templates](#concept-markup)

## Concepts

* <a id="concept-pubsub"></a>***``PubSub``*** - scoped ([stage](#concept-stage), [module](#concept-module), [component](#concept-component)) inter-process publication/subscription communication channels for both Cydran and custom non-Cydran based objects.  References to the PubSub object are singleton/static in nature. PubSub is always accessible by default in Cydran [components - (see the constructor)](#concept-component-ex1).  Explicit access to PubSub is allowed to 3rd party/external/custom scripts facilitating integration needs and scenarios. Management of the PubSub resource requires non-Cydran participants to know how to [clean up](#conres-dispose) after themselves to remove any static references that may have been created through PubSub.enableGlobal() method calls.  Examples of PubSub use include:
	<a id="concept-pubsub-msg-ex1"></a>
	```typescript
	// listening for direct messages
	this.on("messageType").invoke(expression);
	
	// listening for broadcast messages
	this.on("messageType").forChannel("channelName").invoke(expression);

	// publish a message directly
	this.message("channelName", "messageType", somePayLoad);

	// broadcast a message
	this.broadcast("channelName", "messageType", somePayLoad);

	// broadcast a message in the Cydran global scope
	this.broadcastGlobally("channelName", "messageType", somePayLoad);
	```

* <a id="concept-stage"></a>***``Stage``*** - a Cydran area of work/influence identified by a CSS selector expression within the DOM. Stage is the root representation of a Cydran instance\play.  Content on the ``stage`` is expressed through the use of Cydran [components](#concept-component), much like actors in a play.  See ``this.setComponent(new CydranComponent()`` below.  A Cydran stage is created through the use of a builder pattern using a static instance reference of the StageBuilder, known generally as ``builder``.

	```typescript
	import { builder, Stage } from "cydran";

	const stage: Stage = builder("body")
		.withDebugLogging()
		.withSingleton("someSvc", SomeSvc)
		.withScopeItem("globalFn", (key?: string) => {})
		.withCapability(describedCapability)
		.withInitializer((stage: Stage) => {
			// this.setComponent(new HomeView());
			stage.setComponentFromRegistry("pg:home");
			const router: Router = stage.get("router");
			router.start();
		})
		.build();

	stage.start();
	```
* <a id="concept-module"></a>***``Module``*** - a first class citizen of the Cydran ecosystem defining a grouping of related objects/code providing "black box" boundary use for the provision and use of services and [components](#concept-component) within Cydran.  The purpose of a Cydran module is a formal encapsulation of things that share a common scope for messaging and service locator discovery at runtime, such as components and services.  While there is no requirement in simpler applications to introduce multiple separate modules, it can be useful for more advanced cases of complex functionality. It is not necessary to expose all the internals contained within a given module to other modules.  Only components and services that must be exposed need be while addtional functionality may remain private, unshared, and non-visible.

	<span style="font-weight: bold; color: red;">***IMPORTANT NOTE:*** A Cydran module is a separate and distinct concept from that of a Javascript module.</span> A Cydran module is established/defined as follows:

	```typescript
	const module: Module = builder.getModule("<namespace>");
	module.registerPrototype("<svc_identifier>", SomeObjOrRef);
	module.associate(SomeObjOrRef);
	```
* <a id="concept-component"></a>***``Component``*** - Cydran components are intended to be declarative, non-conflicting units of UI/UX functionality that will ***NOT*** produce any unintended side-effects; a functionally practical "black box". Components are default participatory members of the Cydran [PubSub](#concept-pubsub) framework and express the same [PubSub method signatures](#concept-pubsub-msg-ex1) by default.
	<a id="concept-component-ex1"></a>

	```typescript
	const TEMPLATE = "<div>... markup here ...</div>";
	class App extends Cydran.Component {

		private count: number = 0;

		constructor() {
			super(TEMPLATE);
			this.on("msgType").forChannel("name").invoke(this.someMethod);
			this.count = 0;
			this.msg = "";
		}

		someMethod() {
			this.count++;
		}
	}
	```
* <a id="concept-scope"></a>***``Scope``*** - Registered objects become available for evaluation/utilization within the local scope of the processing function.  Cydran ``scope`` is found or defined in three (3) locations oraganized by structural heiarchy:
	* <a id="concept-scope-stage"></a>``stage``: the root scope of all scoped contexts and behaves as a global scope for the specified instance of Cydran. [``module``](#concept-scope-module) scopes inherit from this context.

	* <a id="concept-scope-module"></a>``module``: a child scope object of [``stage``](#concept-scope-stage) scope. All objects defined in [``stage``](#concept-scope-stage) scope are available in ``module`` because of inheritance.  A newly registered object in this scope with the same id/signature as defined in inherited contexts only overrides the named object within the immediate specific realm or context of this ``module``. The [``stage``](#concept-scope-stage) references to the the object signature and any external accessor remain without impact or effect beyond the immediate realm of activity. [``component``](#concept-scope-component) scopes inherit from this context including overridden object references.

	* <a id="concept-scope-component"></a>``component``: a child scope object of [``module``](#concept-scope-module). All objects defined in both [``stage``](#concept-scope-stage) and [``module``](#concept-scope-module) scopes are available here because of inheritance.  As with the [``module``](#concept-scope-module) context, a new object placed in this scope with the same id/signature as defined in inherited contexts only overrides the named object within the imediate specific realm or context of this component. The [``stage``](#concept-scope-stage) and [``module``](#concept-scope-module) references to the the object signature and any external accessor remain without impact or effect beyond the immediate realm of activity.

	Typical scoped object registration in Cydran occurs during instantiation of any particual scope context but may also occur at any point thereafter.
	
	Stage [``scope``](#concept-scope-stage) registration may appear as follows:

	```typescript
	builder("body")
		// logging
		.withDebugLogging()
		// global scope definition
		.withScopeItem("upper", (str: string) => str.toUpperCase())
		.withScopeItem("lower", (str: string) => str.toLowerCase())
		// additional work here
		.withInitializer((stage: Stage) => {
			stage.getScope().add("key", obj);
		})
		.build()
		.start();
	```	
	Within module [``scope``](#concept-scope-module):

	```typescript
	const scope: Scope = someModule.getScope();
	scope.add("somekey", (var0?: any) => {
		let retval: any = var0;
		return retval;
	});
	```
	Within component [``scope``](#concept-scope-component):

	```typescript
	this.scope().add("somekey", (var0?: any) => {
		const ret = var0;
		return abc;
	});
	```
	Registration of objects in the [``stage``](#concept-scope-stage) scope may also happen with the definition of capability:

	```typescript
	function scopeItemCapability(builder: StageBuilder) {
		builder
			.withScopeItem("upper", (str: string) => str.toUpperCase())
			.withScopeItem("lower", (str: string) => str.toLowerCase());
	}

	/* then */

	builder("body")
		// logging
		.withDebugLogging()
		// capability reference
		.withCapability(scopeItemCapability)
		.withCapability(someCustomModuleReference)
		// more yada yada yada
		.build()
		.start();
	```
	Utility of scoped objects/functions occurs within a Cydran [component template](#concept-markup).  The following example uses the reference immediately above regarding the "upper" and "lower" objects established in the [``stage``](#concept-scope-stage) scope.  Reference to a scoped object/function occurs with the first occurance found in ascending order from [``Component``](#concept-scope-component)->[``Module``](#concept-scope-module)->[``Stage``](#concept-scope-stage) contexts.

	```typescript
	// within model
	this.attributeX == "abc";
	// within template
	{{ upper(m().attributeX) }} == ABC

	-- or --

	// within repeat item or value
	obj.attributeY == "ABcDE";
	// within template
	[[ lower(v().attributeY) ]] == abcde
	```
* <a id="concept-model"></a>***``Model``*** - A programatic representation of a Cydran [component](#concept-component).  Access to the [model](#exp-model) is granted through [template markup](#concept-markup), fully qualified/valid [expressions](#exp), and by the ``this`` - also known as the [``m()``](#exp-model) functional alias in a template - keyword in a [programmatic](#concept-component-ex1) context.

* <a id="concept-mvvm"></a>***[``Mvvm``](https://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93viewmodel)*** - abstracted base model functional implementation for Cydran.  Mvvm instances are assigned to each [binding representation ](#concept-markup)in Cydran templates.  No direct/programatic access is allowed.

* <a id="concept-elemmed"></a>***``ElementMediator``*** - functionality used by [Mvvm](#concept-mvvm) to reflect desired changes in the DOM.  Element mediators are the means of behavioral encapsulation and extension without alteration of the framework internals. An example might be to include markdown as part of a [component](#concept-component).

* <a id="concept-modmed"></a>***``ModelMediator``*** - functionality used by [Mvvm](#concept-mvvm) to reflect desired changes in the [model](#concept-model) of the Cydran [component](#concept-component)

* <a id="concept-digest"></a>***``Digest``*** - process by which both the [ModelMediators](#concept-modmed) and [ElementMediators](#concept-elemmed) synchronize the correct specified objects and/or values with each other to be refelcted in the [UI/UX](#concept-markup) of the application.  Digests occur as specific Cydran lifecycle events and methods are invoked.  A digest cycle can be invoked deliberately from a Cydran component, but should only be done with care and understanding of the ramifcations.

	```typescript
	// Inside of a Cydran component
	public someMethod() {
		// no-arg call
		//   - anonymous function, and empty array will be supplied automatically.
		this.$apply();
		// or
		// @param: Function -
		// @param: Array<any> - arguments
		this.$apply(() => {}, []);
	}
	```
* <a id="concept-events"></a>***``Events``*** - [Template](#concept-markup) [events](#exp-on) are defined by the standard Javascrpt events supported in the browser/client of choice. There exist also Cydran [lifecycle](#lifecycle) events used in the development of custom Cydran based [components](#concept-component) or [element mediators](#concept-elemmed). If access to the raw JS event is required, it may be explicitly passed in an expression reference as [``$event``](#concept-reserved).  The method/function on the model would have to account for the event as an argument to make it accessible to the function.

	```html
	<!-- template -->
	pfx:onclick="m().doWork($event)"
	```
	```javascript
	// model
	function doWork(evt) { ... };
	```
* <a id="concept-env-props"></a>***``injectable/overridable properties``*** - potential externally sourced or provided property representations of either default and/or custom representations of Cydran/component state.

	```typescript
	builder(<css_selector_string: string>)
		.withDebugLogging() // or other level selection
		.withProperties({
			"cydran.production.enabled": true,
			"custom.property": "xyz"
		})
		.withPrototype(<component_id: string>, <instance: Object>, ["$param('custom.property')"])
		.withInitializer(stage: Stage => {
			stage.setComponent(<instance: Component>);
			// or
			stage.setComponentFromRegistry(<component_id: string>)
		})
		.build()
		.start();
	```
	Current list of reserved properties in the Cydran ecosystem:

	```json
	{
		"cydran.digest.maxEvaluations": 10000,
		"cydran.clone.maxEvaluations": 50,
		"cydran.equals.maxEvaluations": 50,
		"cydran.production.enabled": false,
	}
	```
	Not yet implemented but reserved for future use:

	```json
	{
		"cydran.logging.trace.fullstack.color": "#00752d",
		"cydran.logging.trace.color": "#ff9400",
		"cydran.logging.debug.color": "#00752d",
		"cydran.logging.info.color": "#2d57ca",
		"cydran.logging.warn.color": "#ff9400"
	}
	```

* <a id="concept-markup"></a>***``templates``*** are the visual representation of a Cydran [component](#concept-component).  Templates must be represented as strings containing valid HTML, including Cydran [tags](#concept-tags) and [expression](#exp) declarations ***OR*** as an already extant HTMLElement reference at the time of component instantiation. A single restriction is imposed that the template representation have only one (1) root node/element.  Comment nodes, such as ``<!-- comment -->``, are allowed as the exception and will not cause issue.  Cydran HTML component representations can even be nested within a Cydran [repeat structure](#exp-each), but must conform to the same rule of one (1) root node per defined template.

	```html
	<!-- some_template1.html -->
	<div>
		<!-- other markup here -->
	</div>

	<!-- or -->
	<!-- some_template2.html -->
	<html>
		<body>
			<!-- populate a region with default component and possibly a value the component can consume -->
			<script type="cydran/region" [pfx:component="zyx"] [pfx:value="(m()|v()).value"]></script>
		</body>

		<template id="something">
			<div>more markup here</div>
		</template>
	</html>

	<!-- or -->
	<!-- some_template3.html -->
	<div>
		<!-- other markup here -->
		<div pfx:each="m().list" pfx:each:mode="generated">
			<template pfx:type="item" pfx:component="zyx">
				<!-- content NOT allowed in this context -->
			</template>
		</div>

		<!-- and more markup here -->
		<div pfx:each="m().list" pfx:each:mode="auto">
			<template pfx:type="item">
				<!-- comment nodes allowed -->
				<span>{{v()}}</span>
			</template>
		</div>
	</div>
	```
	It is the responsiblity of the developer to retrieve and provide the string representation of the template or the HTMLElement reference unless directly represented in a pfx:each scenario:

	```javascript
	// Template Access Methodologies
	* const TEMPLATE = document.querySelector("template[id=name]").innerHTML;
	* const TEMPLATE = "<div>[more markup here]</div>";
	* const TEMPLATE = doJavascriptCallThatReturnsString();
	* const TEMPLATE = doJavascriptCallThatReturnsHTMLElement();
	```
	***<span style="color: red;">When referencing a component as the root element in a Cydran pfx:each context, the finished markup of the represented component <span style="text-decoration: underline; color: black;">MUST</span> conform to the supported markup grammar of the target browser/device or there may be adverse behaviors. </span>***
	See <a href="https://www.w3.org/TR/html52/syntax.html#foster-parenting" target="_new">documentation</a> on the specifics of why/when this "foster parenting" occurs.

	```html
	<!-- component template representation -->
	<template id="some_unit">
		<div>some stuff</div>
	</template>

	<!-- use of component -->
	<table pfx:each="m().some_list" pfx:each:mode="generated">
		<template pfx:type="item" pfx:component="some_unit"></template>
	</table>

	<!-- result -->
	<!-- div tags gets relocated here -->
	<div>some stuff</div>
	<table>
	<!-- div tags not allowed here -->
	</table>
	```
* <a id="concept-reserved"></a>***``reserved words``*** - limited and specific in nature and function.  There are only four (4) reserved words used in a Cydran context but extends to six (6) if including two (2) method calls on the Cydran Component interface contract:

	* <a id="conres-apply"></a>``$apply()`` - Similar in name to the Javascript ``Object.apply()`` method. Notwithstanding, special consideration is provided to the requirements of the Cydran [lifecycle](#lifecycle). This is for use in more advanced scenarios of custom component or mediator development.

		```typescript
		// inside a Cydran component method
		// this.$apply(fn: Function, []: any);
		this.$apply(() => { }, []);
		```
	* <a id="conres-dispose"></a>``$dispose()`` - Method signature indicating to Cydran that additional cleanup is to occur before disposal of Component or plain JS object previously registered with Cydran.

	* <a id="conres-event"></a>``$event`` - Reference to the raw Javascript event object defined in any Cydran template [on[event]](#concept-events) attribute definition.  The $event represents the raw JS "click" event when invoked in the example below.

		```html
		<button c:onclick="m().someMethod($event)">
		```
	* <a id="conres-index"></a>``$index`` - Reference to the argument index order position value in a predicate for filtering and pagination in a repeated Cydran structure.
	
		```javascript
		.withPredicate("$index >= p(0) && $index < p(1)", "m().value0", "m().value1")
		```
	* <a id="conres-prop"></a>``$prop`` - Environment parameter injection

		```javascript
			.withPrototype("key", <Object>, ["$prop:key_value"]).
		```
		The associated class will need to allow/account for a constructor argument to utilize the injected value.

	* <a id="conres-stage"></a>``$stage`` - Reserved key name to the Stage reference of the Cydran instance.  Also referenced in the Ids object of Cydran.

		```typescript
		const stage:Stage = this.get<Stage>("$stage");
		/* or */
		import { Ids } from "cydran";
		const stage:Stage = this.get<Stage>(Ids.STAGE);
		```
## <a id="concept-prefix"></a>Cydran Prefix/Namespace

```text
The default namespace declaration in Cydran based HTML templates is "c:".
```
The namespace may be overridden through the use of ``ComponentConfig.withPrefix(prefix: string)`` but is <span style="color: red;">***NOT***</span> recommended without a full understanding of the ramifications and side-effects of doing so.  This documentation will <span style="color: red;">***NOT***</span> detail those particular issues.  Documentation references will show ``pfx:`` in examples with an implied and clear reference to the internal default Cydran prefix declaration.

All Cydran attribute uses are referrant to the declared namespace of the originating component; defaulting to the originating Cydran internal namespace, unless explicitly specified otherwise.  Third party and unofficial components may use the default namespace as long as all component identifiers are unique and distinctive from reserved names and identifiers within Cydran.  <span style="color: red;">***Attempting to use a Cydran reserved identifier for 3rd party components will result in an Error produced within Cydran while logged to the console, and the registration and use of the component disallowed.***</span> Reserved identifiers are, by design and intent, uncomomn in their formulation and should not present any difficulty to 3rd party developers in their respective coding activities.

## <a id="concept-tags"></a>[Tags](#concept-markup)
There are only two (2) markup/html tags that Cyran has any specific interest in aside from the normal DOM operations of the browser.

* <a id="#tag-script"></a>``<script>`` <a href="https://www.w3.org/TR/html52/semantics-scripting.html#element-attrdef-script-type" target="_new">" ...allow(s) authors to add interactivity to their documents"</a> with a special emphasis on the ``type`` attribute indicating both provenance and purpose by use of a custom mime-type. "Authors must use a valid MIME type that is not a JavaScript MIME type to denote data blocks".  Cydran uses ``cydran/region``. Cydran may incorporate additional mime-types at a later date using a ``cydran/<something>`` pattern to denote declared functionality.

	```html
	<script type="cydran/region" ...></script>
	```
	Setting the ``type`` attribute to a specific value other than known and registered mime-types "means that the script is a data block, which is not processed. None of the script attributes (except type itself) have any effect on data blocks".

	While data block attributes are stated as 'ignored' by the HTML standard for rendering or operational purposes, they are not disallowed and ARE recognized as part of the DOM as long as they conform to the base rules of attributes. The ``<script>`` tag with a ``cydran/region`` type requires custom attribute references for Cydran to function properly:

	* ``pfx:name`` - indicates a declared and known mutable/changable region of the DOM within the scope and control of the Cydran framework.
	* ``pfx:component`` - a key value of a registered Cydran component to be injected as the visual/functional representation of the model.  Without this attribute, the node is considered a Cydran region.
	* ``pfx:value`` - optional attribute of the model value reference assignment in the declared region/component space for component consumption.
	* ``pfx:module`` - optional attribute with an explicit name value of the desired Cydran module association.
	* ``pfx:lock`` - optional attribute to indicate whether the component is replaceable.  Default is ``false``.

	Either ``pfx:name`` or ``pfx:component`` attributes are required but are NOT mutually exclusive in their use. The ``pfx:value`` attribute is optional but may be needed for proper data binding within the Cydran context.  The ``pfx:module`` attribute value is implied to be the default module unless otherwise provided with a discreet name of an existing registered Cydran module.

* ``HTML <template> tags`` <a href="https://www.w3.org/TR/html52/semantics-scripting.html#the-template-element" target="_new"> are "...used to declare fragments of HTML that can be cloned and inserted in the document by script."</a> Utilization within Cydran is to provide for visual representation of a Cydran component within two specific scenarios:
	1) Isolated template for use in a named component
	2) Inline representation of a Cydran ``pfx:each`` item with an anonymous component OR bookmark for a named component in the same place.

		```html
		<template id="template_name/id">
			<div>
				<!-- additional nodes -->
			</div>
		</template>
		```
		See the Cydran [pfx:each section](#exp-each) for more info.

## <a id="concept-attribute"></a>[Cydran HTML Attributes](#concept-markup)
All [Cydran attribute](#core-attributes) values are evaluated as being "truthy" or not.

Additional custom behavior and functionality can be defined through the development and use of custom [model mediators](#concept-elemmed) and [element mediators](#concept-modmed).

* <a id="exp-custom"></a>***``pfx:[custom]``*** - use of custom [ElementMediator](#concept-elemmed) functionality is availble by extending the Cydran ElementMediator class.

	```html
	<div pfx:markdown="m().mdvalue"></div>
	<!-- or -->
	<div pfx:md="m().mdvalue"></div>
	```
There exist 4 primary types of attributes:

1) invokable statement

	```typescript
	// code in component
	public doWork() { ... }
	```
	```html
	<!-- code in markup -->
	<input type="button" c:onclick="m().doWork()"/>
	```
2) read/eval only expression

	```typescript
		// code in component
		private readonly xyz = "Z";
	```
	```html
		<!-- expression in markup -->
		<span id="[[ m().xyz ]]"></span>
	```
3) string literal

	```html
		<!-- code in markup -->
		<div c:if="m().wkval == 'some_string_value'"></div>
	```
4) assignable expression

	```typescript
	/* code in component */
	this.modelAttributeName: string = "XYZ";
	```
	```html
	<!-- code in markup -->
	<input type="text" pfx:model="m().modelAttributeName">
	```

<a id="core-attributes"></a>The following attributes are "core" parts and fully present in Cydran:

* <a id="exp-on"></a>***``pfx:on[event]``*** - support of any/all event types as supported by the runtime platform. Access to the [raw Javascript event](#conres-event) is available through explicit argument reference.

	```html
	<input type="text" pfx:onblur="m().doWork()" value="{{m().variable}}"></input>
	<!-- or -->
	<a pfx:onclick="m().doWork($event)">Some Link</a>
	```
	```typescript
	/* called method */
	doWork(evt: Event): void {
		console.log(evt);
	}
	```
* <a id="exp-id"></a>***``pfx:id``*** - creates a programatic reference to the HTML element the attribute is attached to in a component scoped map for later use/reference helping to avoiding messy or expensive DOM traversals during the component [lifecycle](#lifecycle).

	```html
	<input type="text" pfx:model="{{m().address.lastName}}" pfx:id="lastName" />
	```
	Accessible in the component logic as:
	```typescript
		const el: HTMLElement = this.forElement("lastName");
	}
	```

* <a id="exp-checked"></a>***``pfx:checked``*** - The form element (either radio or checkbox) shall express a checked status.

	```html
	<input type="checkbox"
		pfx:checked="!m().lineEditable"
		pfx:onchange="m().toggleLineEditable()" />
	```
* <a id="exp-class"></a>***``pfx:class``*** - The named CSS class (i.e. someClass) will be added to the HTMLElement ``class`` attribute if the expression (i.e. m().items.length > 0) evaluates ***truthy***.

	```html
	<ul pfx:class="{someClass: m().items.length > 0}"></ul>
	```
* <a id="exp-enabled"></a>***``pfx:enabled``*** - HTMLElement ``enabled`` boolean attribute expressed or removed by expression evaluation

	```html
	<button pfx:onclick="m().load()" pfx:enabled="!m().loading">Run</button>
	```
* <a id="exp-readonly"></a>***``pfx:readonly``*** - HTMLElement ``readonly`` boolean attribute expressed or removed by expression evaluation

	```html
	<input type="text"
		pfx:readonly="!m().lineEditable"
		pfx:model="m().address.postalCode" />
	```
* <a id="exp-style"></a>***``pfx:style``*** - CSS style representation as expressed through provided expression and merged into associated HTMLElement ``style`` attribute.

	```html
	<div class="container column"
		pfx:style="{border: '1px solid', borderColor: m().color}"></div>
	```
* <a id="exp-forcefocus"></a>***``pfx:force-focus``*** - force focus on a specific DOM element.

	```html
	<input type="text" pfx:force-focus="m().focusForced">
	```
* <a id="exp-model"></a>***``pfx:model``*** - Binding representation of the model to the presentation.  Any modification of the value representation of the input type will be propagated to the model and visa versa.  Representations with more than one possible value, such as a multi-select list, should be represented as an Array object.  (See [``pfx:each``](#exp-each) and [``v()``](#exp-value-alias))

	```html
	<input type="text" pfx:model="m().post.title" />
	```
* <a id="exp-hidden"></a>***``pfx:hidden``*** - HTMLElement ``hidden`` boolean attribute expressed or removed by expression evaluation

	```html
	<span pfx:hidden="m().name.nick.length > 0">{{m().name.nick}}<br /></span>
	```
* <a id="exp-if"></a>***``pfx:if``*** - Specific use cases may express requirements that exceed the capability of the default HTMLElement hidden attribute.  Removal of a node from the DOM may be desireable while maintaining a reference/bookmark to desired location of placement if circumstances change.

	```html
	<div pfx:if="!m().hideImage"><img src="pathtoimg.jpg" /></div>
	```

* <a id="exp-each"></a>***``pfx:each``*** - Repeating Cydran stuctures (arrays) can be expressed with keyword and expresive structure.  

	* <a id="exp-each-mode"></a>***``pfx:each:mode``*** - **Required** [each](#exp-each) attribute indicating the each identity strategy of list elements as indicated by reserved word:
		* <a id="exp-each-mode-none"></a>***``none``***: The repeat item data source context is assumed to have an ``id`` attribute with a unique value.  Any context lacking the ``id`` field will log an Error but continue to render unless otherwise specified with an [``pfx:each:idkey``](#exp-each-idkey) attribute.  Such a circumstance may produce unexpected behaviors in the [``pfx:each``](#exp-each) render portion of the component and other adverse artifacts.  Use of [``pfx:each:idkey``](#exp-each-idkey) will cause the name ``id`` field reference to be used instead.

			```text
			pfx:each:idkey="fieldX" => reference an id in the indicated field of each item
			```
		* <a id="exp-each-mode-generated"></a>***``generated``***: An identity reference will be added to the current item structure with the field name of ``id`` if not already extant with a v4 uuid value.  Unique enforcement is _ONLY_ applied to the expectation of generated id's and _NOT_ to potential conflicts arrising from items of the context or list that already have an id field present.

			```text
			pfx:each:idkey="<field_name>" => produce an uuidv4 in the indicated <field_name> attribute of each item
			```
		* <a id="exp-each-mode-expression"></a>***``expression``***: a computed identity value is to be derived from the repeat item itself with a provided expression.  Such a strategy becomes neccessary with lists of primitives or other lists of objects where an non-extant id attribute composited into the existing data structure is disallowed or undesireable.

			```text
			pfx:each:expression="v()" => reference to the evaluated expression value
			```
	* <a id="exp-each-idkey"></a>***``pfx:each:idkey``*** - **Optionally Required** attribute if designated/desired id field name is other than "id".  Applies to [``none``](#exp-each-mode-none) and [``generated``](#exp-each-mode-generated) modes of [``pfx:each``](#exp-each) operations

		```html
		<select pfx:each="m().items"
			pfx:each:mode="none|generated"
			pfx:each:idkey="xyz"
			pfx:model="m().selectedDropdownOption">
			<!-- ... -->
		</select>
		```
	* <a id="exp-each-expression"></a>***``pfx:each:expression``*** - **Contextually Required** attribute if [``pfx:each:mode``](#exp-each-mode) indicates "expression" with a computed id value within the [``pfx:each``](#exp-each) item context.

		```html
		<select pfx:each="m().items"
			pfx:each:mode="expression"
			pfx:each:expression="v()"
			pfx:model="m().selectedDropdownOption">
			<!-- ... -->
		</select>
		```
	The ``<template>`` tag with an attribute ``pfx:type="item"`` forms the basis of ``pfx:each`` item representation.  Template representation for a list/array item is composed as an anonymous Cydran component with its presentation expressed between ``<template>`` tags. A lack of any content representation will cause an Error to be thrown unless the ``pfx:component`` attribute is utilized as a placeholder for a named component. In such a circumstance, an Error will be thrown if content does exist between the ``<template>`` tags.
	
	Five (5) template types describe the basis of the ``pfx:each`` structure:

	* ``empty`` - to be rendered/displayed when the source list/array is empty or null
	* ``first`` - representing metadata or object not part of the bound list/array in context of 'before any items'.  There may exist multiple ``first`` templates and will be presented in order of declaration.
	* ``item`` - default representation of each item in the list/array after ``alt`` template expression evaluations.
	* ``after`` - the tail end of the represented list/array opposing ``first`` or as 'after all is done'.  There may exist multiple ``after`` templates and will be presented in order of declaration.
	* ``alt`` - representation is contingent on truthiness of expression as an alternative to the default of the ``item`` template type.  First matching ``pfx:test`` expression in order of declaration is used before ``item`` template selected as the default.

	Additional supported attributes on the ``<template>`` element used in a [``pfx:each``](#exp-each) context are:

	* ``pfx:component``- optional, referencing a Cydran component to be injected in lieu of the content of the ``<template>`` tag.  If the attribute is utilized and there exists content between the ``<template>`` tags, Cydran WILL throw an Error.

	* ``pfx:value`` - optional, typically the current iterative value in the list/array sequence is injected but an explicit or modified value may be specified by expression/functional reference.  May be used in combination with/without the ``pfx:component`` attribute.

	* ``pfx:test`` - unless ``pfx:type="alt"`` is present this attribute is optional/ignored.  It will contain a standard expression for use in conjunction with a ``pfx:type="alt"`` template.

		```html
		<template pfx:type="alt" pfx:test="v().test == true"></template>
		```
	<span style="color: red;">**WARNING**</span>: ``<template>`` tag content representation <span style="color: red;">**must**</span> have a single root level HTMLElement representation - excluding the presence of comments.  Either the immediate content representation or the component visualization representation MUST result in a single root HTMLElement declaration.

	```html
	<!-- One or the other - not both -->
	<!-- Mutual Exclusivity Requirement -->

	<template pfx:component="xyz" pfx:value="v()" pfx:type="item">
		<!-- only comments allowed here and xyz component's template must have a single HTMLElement root -->
	</template>

	<!-- OR -->

	<template pfx:value="v()" pfx:type="item">
		<!-- DIV tag is the single root -->
		<div>
			<hr />
			<!-- additional markup -->
		</div>
	</template>
	```
## <a id="exp"></a>[Expressions](#concept-markup)
An expression in Cydran is any valid Javascript expression that results in a value, object field reference, or functional invocation. <span style="color: red;">The Javascript ``strict`` keyword is universally utilized and enforced.</span>  Cydran expressions are used in specific [element mediators](#concept-elemmed) and within [curly brace](#exp-dynamic-anonymous) and [box bracket](#exp-onetime-anonymous) contexts.

### <a id="exp-core"></a>[Core Cydran Functional Expressions](#concept-markup)
* <a id="exp-model-alias"></a>``m()`` - reference to the defined members and functions/methods of the instantiated Cydran component model.

	```html
	<input type="text"
		pfx:onblur="m().doWork()"
		pfx:model="m().variable"></input>
	```
* <a id="exp-value-alias"></a>``v()`` - reference to the model array item within a [repeating or "each"](#exp-each) context or defined Cydran [region](#tag-script) with an assigned component

	```html
	<option value="{{v().id}}">{{v().title}}</option>
	```
* <a id="exp-param"></a>``p(n)`` - utilized in special context of predicate expression formulation to indicate a parameter value representation supplied as an indexed argument to be evaluated as part of the predicate expression.

	```javascript
	.withPredicate("$index >= p(0)
		&& $index < p(1)", "m().value0", "m().value1")
	```
### <a id="exp-anonymous"></a>[Anonymous Value Expression](#concept-markup)
* <a id="exp-dynamic-anonymous"></a>``{{}}`` (double brace bracket) - anonymous reference in a Cydran [template](#concept-markup) containing a valid Javascript (JS) expression with the expectation of a return value to be represented in the visible render of the active [component](#concept-component)... it participates in the digest cycle.

	```html
	<div>{{ m().data.value1 }}</div>
	<!-- or -->
	<div id="{{ m().data.value1 }}"></div>
	```
* <a id="exp-onetime-anonymous"></a>``[[]]`` (double box bracket) - same as the [double brace bracket](#exp-dynamic-anonymous) expression with a singular distinction of NOT participating in the Cydran [digest](#concept-digest) cycle once rendered.  It is a "one and done" kind of operation.  This is intended for "read-only" kinds of operations where a value change representation does not occur, is not needed, or undesired in the represented context.

	```html
	<label for="[[ m().id ]]">{{ i18n(m().labelValue) }}</label>
	<!-- or -->
	<div id="[[ m().id ]]">some content here...</id>
	```
## <a id="lifecycle"></a>Lifecycle Events
* Parent
	* [Before](#lifecycle-parent-before) - Added, Changed, Removed
	* [After](#lifecycle-parent-after) - Added, Changed, Removed
* Child
	* [Before](#lifecycle-child-before) - Added, Changed, Removed
	* [After](#lifecycle-child-after) - Added, Changed, Removed
* [OTHER](#lifecycle-other) - Dispose, Nesting Change

### <a id="lifecycle-parent-before"></a>PARENT - Before
* ``Events.BEFORE_PARENT_ADDED``
	* Recipient: Component upon which the event occurred
	* Occurs: After state change occurrence
	* Significance: New parent is set in component when prior parent was null

* ``Events.BEFORE_PARENT_CHANGED``
	* Recipient: Component upon which the event occurred
	* Occurs: After state change occurrence
	* Significance: New parent set regardless of prior or new parent being null

* ``Events.BEFORE_PARENT_REMOVED``
	* Recipient: Component upon which the event occurred
	* Occurs: After state change occurrence
	* Significance: Parent is set null when prior parent was non-null

### <a id="lifecycle-parent-after"></a>PARENT - After
* ``Events.AFTER_PARENT_ADDED``
	* Recipient: Component upon which the event occurred
	* Occurs: After state change occurrence
	* Significance: New parent is set in component when prior parent was null

* ``Events.AFTER_PARENT_CHANGED``
	* Recipient: Component upon which the event occurred
	* Occurs: After state change occurrence
	* Significance: New parent set regardless of prior or new parent being null

* ``Events.AFTER_PARENT_REMOVED``
	* Recipient: Component upon which the event occurred
	* Occurs: After state change occurrence
	* Significance: Parent is set null when prior parent was non-null

### <a id="lifecycle-child-before"></a>CHILD - Before
* ``Events.BEFORE_CHILD_ADDED``
	* Recipient: Component whose child has changed
	* Occurs: Before state change occurrence
	* Significance: New child component is set where child within affected region was null

* ``Events.BEFORE_CHILD_CHANGED``
	* Recipient: Component whose child has changed
	* Occurs: Before state change occurrence
	* Significance: New child component is set regardless of prior region population

* ``Events.BEFORE_CHILD_REMOVED``
	* Recipient: Component whose child has changed
	* Occurs: Before state change occurrence
	* Significance: Child is set null when prior child was non-null

### <a id="lifecycle-child-after"></a>CHILD - After
* ``Events.AFTER_CHILD_ADDED``
	* Recipient: Component whose child has changed
	* Occurs: After state change occurrence
	* Significance: New child component is set where child within affected region was null

* ``Events.AFTER_CHILD_CHANGED``
	* Recipient: Component whose child has changed
	* Occurs: After state change occurrence
	* Significance: New child component is set regardless of prior region population

* ``Events.AFTER_CHILD_REMOVED``
	* Recipient: Component whose child has changed
	* Occurs: After state change occurrence
	* Significance: Child is set null when prior child was non-null

### <a id="lifecycle-other"></a>Other
* ``Events.COMPONENT_NESTING_CHANGED``
	* Recipient: Global
	* Occurs: When the nesting of components is changed
	* Significance: When the nesting of components is changed.  This should be very infrequently.

* ``Events.BEFORE_DISPOSE``
	* Recipient: Component upon which the event occurred
	* Occurs: Before disposal of component
	* Significance: Last gasp of component (requisite clean-up)
