Intro to Programming MD

Chapter: Montgomery Blair High School

Team Members: Simeon Meseret, Yosef Kiros, Srian Reddi
Business: The Woodmoor Pastry Shop

Project Overview:
This project was created as part of a FBLA Intro to Programming Project, more specifically a digital ordering system for the Woodmoor Pastry Shop.

Problem Statement:
Many small businesses are expanding their services by offering customers the ability to place orders digitally. Develop a digital ordering system for a local business of your choice that provides customers with a convenient and user-friendly ordering experience. Your program should allow customers to browse products or services, place and manage
orders, calculate purchase totals, and review order information. Competitors should determine the specific features and functionality that best support the needs of the selected
business and its customers.

Your program should also account for real-world situations, such as unavailable items,
inventory limits, invalid entries, or customer budget constraints.
Use any programming language or environment that demonstrates your understanding of
variables, conditionals, loops, functions, lists or arrays, user input, and basic program
organization.

How can your system improve the customer experience while helping a local business operate
more efficiently?

Programming Concepts:

We organized our products using JavaScript arrays and objects. Each product stores information about the product such as its name, price, category, and inventory, allowing us to manage multiple products in a consistent structure. 

Our displayProducts function uses this product information to dynamically generate product cards. This avoids having to manually write the HTML for every individual product. 

We also use a separate collection for seasonal products. Our JavaScript checks this collection and displays the available seasonal items in their own section. 

Our addToCart function first checks whether the selected product exists and whether enough inventory is available. It then either adds the product to the cart or increases its quantity, while preventing customers from exceeding available inventory. 

Our JavaScript calculates the subtotal by adding the prices of the selected products and multiplying by their quantities. It then calculates the 6% sales tax and adds it to the subtotal to determine the final total. 

We use HTML form fields to collect customer information, while JavaScript handles validation. For example, our pickup-date validation checks that the selected date is not in the past. 

Our admin login uses JavaScript to compare the entered passcode with the current access code. When the administrator logs out, the system generates a new six-digit code for the next login. 

We also created a separate admin section that displays image credits. This helps us keep track of the sources used for the product images throughout the website. 

The gallery is generated using our product information and image sources, rather than manually creating each element. For the FAQ, we used HTML’s built-in details and summary elements, which allow customers to expand and collapse answers. 

