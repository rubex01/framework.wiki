Views are devided into 3 sections and can be found in the `Views` at the root of the project. Components, layouts and pages. They are compiled on every web page load when in development mode, this can be disabled in the .env file. Compiling is disabled in the production environment.

The `Storage/App/CompiledTemplates` folder contains all the compiled files.

## Components

Components are meant for small pieces of code that can be reused. Think of the navigation bar, a contact form or a footer. Components have a .component extension. The components can be included in either the layout or page with a simple tag: `{{ @include(component) }}`. Lets take a look at a small component:

```php
<div class="navbar">
    <div class="navbar-brand">
        <img class="navbar-brand-image" src="/assets/image.png" />
    </div>
    <div class="navbar-items">
        <ul class="navbar-list">
            <li class="navbar-list-item">
                <a href="/home">Home</a>
            </li>
            <li class="navbar-list-item">
                <a href="/shopping-basket">Shopping basket</a>
            </li>
            <li class="navbar-list-item">
                <a href="/account">My account</a>
            </li>
        </ul>
    </div>
</div>
```

We can also use parameters in components. We need to declare which parameters we are going to use at the top of the file like this: 

```
{{ @parameters(componentname: $parameter1, $parameter2, $parameter3) }}
```

Then we can use these variables in the components. On the page or layout where we use a component we need to add the parameters in the ```@include()``` function. Check this out: 

```{{ @include(componentname($parametervar1, $parametervar2, $parametervar3)) }}```. 

It is nice to use these parameters for components that are used all over the place with different text or contents. Think of a title component or a default table.

## Layouts

Layouts have a .layout extension. Layouts can be generated using the `php Framework/Commands/Run.php` command. Run the command, choose `Create` then choose `layout` and the framework will create a layout file for you. The layout can include components and it contains a `{{ @content }}` tag where the page content is put. 

Lets take a look:

```php
<html>

<head>
    {{ @include(assets) }}
</head>

<body>

    {{ @include(navbar) }}

    {{ @content }}

    {{ @include(footer) }}

</body>

</html>
```

## Pages

Pages use the .page extension. Often pages will contain or work with data that they will receive from the controller. Lets make a small page that displays all the products that are received from the controller:

```php
<div class="content">

    <div class="products">
        {{ @for($products as $product) }}

            {{ @if(product['stock'] > 0) }}

                <div class="product">
                    <div class="product-image">
                        <img src="/product-image/{{ $product['image'] }}" />
                    </div>
                    <div class="product-title">
                        {{ $product['title'] }}
                    </div>
                    <div class="product-price">
                        {{ $product['price'] }}
                    </div>
                </div>

            {{ @else }}

                <div class="product-outofstock">
                    Out of stock
                </div>

            {{ @endif }}

        {{ @endfor }}
    </div>

</div>
```

## Rendering pages with a controller

To render a certain page and connect a layout to the page we use the `Pages` class that is included in the framework. In the controller method we use the following code to render a page for the user:

```php
public function index()
{
    return Pages::view('default', 'example', ['title' => 'This is an example']);
                           ^          ^          ^
                    the layout     the page      the data that is sent to the page
}
```

## The pages class

The pages class in the framework holds the functionality for returning pages, passing data caching etc. Let's see some of the functionality:

**The parameters of `Pages::view()`**

_layout_

This contains the layout that will be used to insert the page into. It can be found in the `Views/Templating/Layouts` folder. The `.layout` extension is not needed in the parameter. If your layout is in a sub folder you will need to fill the parameter like this: `folder/default`

_page_

This contains the page that will be inserted into the layout. It can be found in the `Views/Templating/Pages` folder. The `.page` extension is not needed in the parameter. If your page is in a sub folder you will need to fill the parameter like this: `folder/home`

_dataToPassOn_

This contains an array that contains data that will be send to the templating. These variables will be accessible in the Page, Layout and all the components that are loaded. 

_cacheEnabled_

This is disabled by default and most likely also disabled in the .env file. It is only meant to be used in production on pages that are completely static like the contact page for example. If enabled, the first time the page is loaded the rendered HTML will be saved and served on future requests to prevent unneaded processing power. By default the cached files last 1 day.



