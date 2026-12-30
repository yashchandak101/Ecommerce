# DjangoEcommerce

An online store built with Django, where several vendors can sell the same product at their own price.

## What it does

- **Accounts:** customers register and sign in with a phone number. Customers and shopkeepers are separate account types.
- **Catalogue:** categories, sub-categories, brands, images and product variants such as size or colour.
- **Vendor pricing:** each shopkeeper sets a selling price and delivery fee per product.
- **Cart:** add, remove and change quantities.
- **Checkout:** pays through Razorpay, then turns the cart into an order with its own order number.
- **Product import:** `scripts.py` loads products from an Excel sheet.
- **Admin:** products, carts and orders are managed in Django admin.

## Stack

Django, PostgreSQL, Razorpay, pandas (for the Excel import)

## Run it locally

You need Python 3.10 or newer, and PostgreSQL with an empty database called `ecomm`.

```sh
git clone https://github.com/yashchandak101/Ecommerce.git
cd Ecommerce/djecomm
python -m venv venv
source venv/bin/activate   # Windows: venv\Scripts\activate
pip install django psycopg2-binary razorpay pdfkit requests pandas openpyxl pillow
```

Set your own database login and Razorpay test keys in `djecomm/settings.py`, then run:

```sh
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

Add products at `http://127.0.0.1:8000/admin/`. The store is at `http://127.0.0.1:8000/`.
