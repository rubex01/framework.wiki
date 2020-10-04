Views are devided into 3 sections and can be found in `Views/Templating`. Components, layouts and pages. They are compiled on every web page load when in development mode, this can be disabled in the .env file. Compiling is disabled in the production environment.

The `Views/Rendered` folder contains all the compiled files.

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

**More info on the Page class here: [Pages](/)**




