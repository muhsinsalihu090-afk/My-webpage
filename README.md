# My-webpage
<!DOCTYPE html>
<html lang="en">
<<link rel="stylesheet" href="style.css">>
    <meta charset="UTF-8">
    <title>My Personal Business Website</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 0;
            background-color: #f4f4f4;
        }
        header {
            background: #0a3d62;
            color: white;
            padding: 20px;
            text-align: center;
        }
        section {
            padding: 20px;
            margin: 15px;
            background: whitesmoke;
            border-radius: 8px;
        }
        img {
            width: 200px;
            border-radius: 70%;
        }
        .products {
            display: flex;
            gap: 15px;
            flex-wrap: wrap;
        }
        .product {
            border: 1px solid #ccc;
            padding: 10px;
            width: 200px;
            border-radius: 8px;
            text-align: center;
        }
        footer {
            text-align: center;
            padding: 10px;
            background: #0a3d62;
            color: white;
        }
    </style>
</head>
<body>

<header>
    <h1>My Personal & Business Website</h1>
    <p>Welcome to my website</p>
</header>

<section>
    <h2>About Me</h2>
    <img src="My photo.JPG " alt="My photo.JPG">
    <p>
        My name is <b>[muhsin salihu[TSU/FSC/CS/24/1141] ]</b>.  
        I am a second year Computer Science student at <b>TSU</b>.  
        I am also a business owner.
    </p>
</section>

<section>
    <h2>My Business</h2>
    <p>
        Business Name: <b>[fashion  design ]</b><br>
        We sell quality products at affordable prices.and good quality just for you we use quality textile for your pleasure and comfort 
    </p>
</section>

<section>
    <h2>here is our samples </h2>
    <div class="samples ">

        <div class="product">
            <h3>sample 1</h3>
            <img src="Product 02.jpg" width="100">
            <p>Price: ₦15,000</p>
        </div>

        <div class="product">
            <h3>sample 2</h3>
            <img src="Product 55.jpg" width="100">
            <p>Price: ₦38,000</p>
        </div>

        <div class="product">
            <h3>sample 3</h3>
            <img src="Product 22.jpg" width="100">
            <p>Price: ₦12,000</p>
        </div>

    </div>
</section>

<footer>
    <p>© 2026 My Personal Website</p>
</footer>

</body>
</html> 
