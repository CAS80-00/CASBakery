Full specification
Project status: portfolio project, Stripe test mode, no real customers.
1. Overview and goals
CAS Bakery is a family-owned small bakery. This web app lets customers place and pay for orders online so the owner can automate the selling process.
Backend	Express (Node.js, JavaScript)
Database	PostgreSQL hosted on Neon
Frontend	React with Vite, JavaScript, Tailwind CSS
Payments	Stripe Elements (test mode)
Hosting	Backend on Render,frontend on Cloudflare Pages,database on Neon

Success criteria:
A customer completes an order and payment without the owner intervening.
Admins see every order with its payment and fulfillment status.
Orders and payments are stored reliably in PostgreSQL.
Root folder: CASBakery, with subfolders backend and frontend. Each has its own .env file (frontend/.env holds the REACT_APP_ keys, backend/.env holds secrets).
2. Scope
In scope
Guest checkout: no customer accounts. Only admins and supervisors log in.
Catalog with categories and product cards (picture, name, price, brief and full description, stock), managed by the admin. The whole website is in English only.
Cart, one promotion code and one gift card per order, automatic discounts.
Pickup or delivery with date and time slots.
Price summary before payment: subtotal, discounts, each tax, delivery fee, total in USD, gift card and amount due.
Stripe payment (card, Apple Pay, Google Pay), confirmation page and email.
Order lookup by order number plus email, and client cancellation within the cutoff.
Admin area: sign in with Google (the only login method), products, categories, stock, taxes, delivery zones, promotion codes, automatic discounts, gift cards, banners, slots, settings, orders, daily report, admins and supervisors with permission toggles.
Out of scope
Customer accounts and order history.
Multiple payment providers or currencies (USD only).
Loyalty points.
Delivery route optimization or live tracking.
Multi-store support and a mobile app.
Production hardening: live Stripe, custom domain, real customers.
3. Business rules
Rule<br>BR-1 Taxes	Definition<br>With the taxes.manage toggle, an admin creates taxes with a name, a<br>percentage rate (0 to 100), an active flag and a scope: the whole<br>catalogue, one or more categories, or one or more products. A tax<br>applies only to the products in its scope. Overlapping taxes all apply and<br>add together: a product covered by a 7% catalogue tax and a 2%<br>category tax pays 9%, shown as two separate lines. Tax names are<br>unique. An admin can also mark a product or a whole category as No tax<br>(tax exempt); that mark overrides every tax scope, so nothing is added at<br>checkout for it. Prices are always shown without taxes; taxes are added<br>on top and shown only in the checkout price summary. Delivery is not<br>taxed. Each order stores a snapshot of everytax and its scope.
BR-2 Delivery	Zones with name, ZIP code list, fee and optional free-delivery minimum.<br>The server matches the country and postal code to a zone. A postal<br>code outside active zones is rejected and the customer may choose<br>pickup. Free delivery applies when the taxable base (after the promotion<br>code)reaches the minimum. Pickupis always$0.00.
BR-3<br>Automatic<br>discounts	Percentage or fixed amount, targeting the whole store, categories or<br>products, with dates. Fixed amounts on products or categories are per<br>unit; on the whole store they apply to the subtotal. If several match, only<br>the one with the greatest saving applies.


Rule<br>BR-4<br>Promotion<br>codes	Definition<br>One promotion code per order, never combined with another code, but<br>combinable with an automatic discount. A code has a name, a code, a<br>percentage or fixed amount, a start and end date and time, a scope (all<br>products, categories or products), an optional minimum order and<br>usage limit, and a calculated status. It applies to the price before taxes,<br>only to the eligible items. A fixed amount applies once to the order and<br>never exceeds the eligible subtotal.
BR-5<br>Calculation<br>order	1) Best automatic discount per line. 2) Subtotal (listed prices, without<br>taxes). 3) Promotion code (only on eligible items, before taxes, cannot<br>exceed the eligible subtotal), spread across the eligible lines. 4) Taxable<br>base = subtotal minus promotion code, calculated per line; lines of<br>products marked No tax (or in a No tax category) have a taxable base of<br>zero. 5) Taxes: each active tax is applied to the taxable base of the lines<br>in its scope (catalogue, category or product), and all lines are summed<br>into one amount per tax; every tax that applies is added, so a second tax<br>gives a second line. 6) Delivery fee. 7) Total = taxable base + taxes +<br>delivery fee. 8) Gift card pays up to the total, after taxes and delivery.<br>Amount due = total minusgift card.
BR-6<br>Rounding	All amounts in integer cents. For each tax, the amount is its rate times<br>the taxable base of all the lines in its scope, so the same tax on several<br>products is one single amount. Taxes are calculated at full precision,<br>summed, and the total tax is rounded up to the next cent. The total is<br>allocated across tax lines (floor each line, leftover cents to the largest<br>remainders). Percentage discounts are rounded up once per line, and a<br>percentage promotion code once on its eligible subtotal. Each tax name<br>is shown as one line in the checkout breakdown; a second tax with a<br>different name is shown on its own line.
BR-7 Stock	f<br>Each product has a stock mode (per day, per week, per month or open)<br>and an amount. Units are reserved at checkout, counted as sold when<br>the Stripe webhook confirms payment, and given back if payment fails,<br>expires or the order is cancelled. Details in section 17.
BR-8 Order<br>lookup	<br>Order number plus email must both match. Errors are generic.
BR-9 Gift<br>cards	A gift card pays part or all of the total after discounts, taxes and delivery,<br>and keeps any remaining balance. It becomes inactive when its balance<br>reaches zero or its validity ends. Details in section 18. Gift cards are<br>offered by the store but sold and handled manually, outside the app: the<br>owner receives the payment directly and an admin issues the card. The<br>app does not calculate or collect any tax on the sale of a gift card; the<br>owner handles that outside the app. Using a card at checkout is a<br>payment,never a discount,so it never changes the tax amount.

4. Roles and user stories
Guest customer
G-<br>1	Browse products<br>by category	Shows picture, price, brief description and availability, all in<br>English.
G-<br>2	Read the site in<br>English	Every page, message and email is in English. There is no<br>language switch.
G-<br>3	Manage the cart	Quantities are editable in the cart and a Remove button deletes<br>one item. Out-of-stock items and quantities above stock are<br>rejected. The Cart tab always shows the number of items in the<br>cart. See G-16.
G-<br>4	Choose pickup or<br>delivery	Delivery requires an address with a country and postal code<br>inside an active zone. Both require a date and a time slot,<br>chosen from the open slots the admin created in the calendar.<br>A daywith no slot left shows No availabilityfor this day.
G-<br>5	Apply a<br>promotion code<br>or gift card	One promotion code and one gift card per order. Invalid, not yet<br>active, expired or used-up codes show a clear error and a<br>second promotion code is rejected. A gift card pays the rest<br>after taxes and deliveryand keeps anyremainingbalance.
G-<br>6	See the price<br>summary	Subtotal (prices without taxes), discounts, one line per tax<br>name with its rate and one summed amount (a second tax<br>appears on a second line), delivery fee, total in USD, gift card<br>and amount due. Product and cart prices everywhere else show<br>no taxes.
G-<br>7	Pay with Stripe	Pay with a card, Apple Pay or Google Pay in the embedded<br>Stripe form. Order confirmed only after the webhook. A failed<br>payment keeps the hold so the customer can retry until it<br>expires, and releases stock when it ends. The confirmation<br>page and email show the full breakdown. See G-18.
G-<br>8	Look up or cancel<br>an order	Order number plus email. Generic error on mismatch. Cancel<br>allowed only before the cutoff.
G-<br>9	Read the Terms<br>and Conditions	A Terms and Conditions link in the footer of every page opens<br>/terms, showing the current published text and its last update<br>date.
G-<br>10	Read the Privacy<br>Policy	A Privacy Policy link in the footer of every page opens /privacy,<br>showingthe currentpublished text and its last update date.<br>i    f
G-<br>11	Choose cookie<br>preferences	On the first visit a banner offers Accept All, Reject Non-<br>Essential and Customize Preferences with equal prominence.<br>Analytics and marketingstayoff and blocked until the visitor


		accepts them. The choice lasts 12 months and can be changed<br>at any time from a floating Manage Cookie Preferences link. The<br>banner is docked at the bottom right (horizontal on desktop and<br>landscape, vertical on a portrait phone) and can be collapsed<br>into a small button.
	Browse	The home page shows the See all Products card and the<br>published category cards. See all Products opens the whole<br>catalogue without categories; a category card opens the menu<br>i
G-<br>12	<br>categories and<br>add products to<br>the cart	filtered to that category. The menu page shows the same card<br>row at the top. Each product card, in the menu and on its own<br>page, has a quantity box (plus and minus) and an Add to Cart<br>button. If the admin turned on the warning box for that product,<br>it asks Add or Cancel first. Out-of-stock products show Out of<br>stock;below 10 available theyshow OnlyN available.
		The home page shows up to 3 active banners at the very top,<br>one row each, with the text moving from right to left without
G-<br>13	See the moving<br>banners	<br>stopping. A visitor can pause the movement with a button, by<br>hovering or focusing a banner, and visitors who prefer reduced<br>motion see the text still. An optional link opens a page of the<br>site or a web address.
G-<br>14	See the home<br>page	The header has the tabs About Us, Orders and Shopping cart<br>(with the number of items). Below it the page shows a welcome<br>banner, then a photo banner of up to 5 pictures that change<br>every 7 seconds, then the catalogue cards created by the admin<br>(See all Products and thepublished categories). See section 20.<br>Pressing a category card on the home page opens the Products<br>page filtered to that category. The card row stays at the top with
G-<br>15	Browse a<br>category and<br>move around	the other category cards and See all Products, so the visitor can<br>change category or see everything. On every page except the<br>home page the header tabs are Home, Products, Cart and<br>Orders, and the tab of the current page is clearly different from<br>the others. See section 20.
		After a product is added successfully, the Cart tab shows the<br>number of items in the cart and a dialog offers three choices.<br>Add More returns to the catalogue and keeps every item.
G-	Add to the cart	<br>Cancel first asks Remove all items from your cart? with Yes and
16	and manage it	i<br>No; Yes deletes all items and returns to the catalogue, No keeps<br>the cart. Pay goes to the checkout. In the cart the customer can<br>change quantities (never above the stock or 99), remove one<br>item,and seesprices without taxes.
G-<br>17	Check out in<br>clear steps	The steps are: 1) contact details (name, email, phone); 2)<br>Pickupor Deliveryfrom a dropdown,then the date and time slot


		set by the admin; 3) the delivery address when Delivery is<br>chosen; 4) payment method (Credit card, Apple Pay or Google<br>Pay); 5) a review summary, then Pay. For Pickup the delivery fee<br>line shows $0.00 and the store address is shown. For Delivery<br>the customer chooses Same as billing, which fills the delivery<br>address from the billing address (card payments only), or<br>Different address, which opens a new delivery address form;<br>the delivery fee is added and summed in the total. Billing and<br>delivery address fields are all required (number and street, city,<br>state or region, postal code, country, with address<br>autocomplete), and so are a phone number and an email.<br>Apple Pay and Google Pay ask only for the delivery address<br>when Delivery is chosen, and no billing form. The review<br>summary shows every product, the taxes, the delivery fee and<br>the total, with an Edit link back to the cart and the refund policy<br>checkbox that links to /terms.
G-<br>18	Pay with card,<br>Apple Pay or<br>Google Pay	The credit card form asks for Name on Card, Card Number, Exp<br>Date and CVV in Stripe fields that validate the entry (format,<br>expiry and card checks) before Pay is enabled. Pay stays<br>disabled until the refund policy checkbox is ticked and every<br>required field is valid. While the payment is processed the<br>button shows Processing and the form is locked. A declined<br>card, wrong details or a failed wallet payment show a clear<br>English message and the customer can retry or choose another<br>method. If the bank asks for extra verification (3D Secure), the<br>verification window opens and the customer returns to the<br>checkout or the confirmation page. Pressing Pay twice never<br>creates two orders or two charges.
		From the moment the payment step opens, the checkout<br>shows a countdown of the 30-minute hold on stock and slot. At
G-<br>19	See how long the<br>order is held	5 minutes left it turns to a warning; at zero Pay is disabled and a<br>message offers Start again, which returns to the cart with all<br>items kept. Going back with Edit releases the hold and a new<br>one starts when the customer continues.
		The About Us tab opens /about-us. It shows the pictures added
G-<br>20	Read the About<br>Us page	by the bakery in a responsive gallery (they load in a good size for<br>the screen and have alt text), a text card with the bakery story,<br>and the store details. If no picture or text has been added yet,<br>onlythe store details are shown.

Admin and supervisor
A-<br>1	Sign in securely<br>with Google	Google Sign-In is the only login method; there are no passwords.<br>Server-side session with a 128-bit random ID in an HttpOnly,<br>Secure, SameSite=Lax cookie; rate-limited attempts. Sign-in<br>works only for pre-registered, active admin emails; any other<br>Google account is rejected.
A-<br>2	Manage<br>categories and<br>product cards	With the inventory.manage toggle: change the See all Products<br>picture, create any number of categories inside it, add products<br>with the + button, set picture, price, descriptions, warning box<br>andpublish toggles. See section 17.
A-<br>3	Manage stock	Set the stock mode (per day, per week, per month or open) and<br>amount for each product. Below 10 the public sees Only N<br>available;an alert email is sent. See section 17.
A-<br>4	Manage taxes	With the taxes.manage toggle, any number of taxes with a name,<br>a rate, an active flag and a scope (whole catalogue, categories or<br>products). The form shows which products each tax covers. The<br>same permission lets the admin mark a product or category as<br>No tax. Rate and scope changes affect onlynew orders.
A-<br>5	Manage delivery<br>zones	Zone name, ZIP list, fee, free-delivery minimum.
A-<br>6	Manage<br>automatic<br>discounts	Percentage or fixed. Target store, category or products. Now a tab<br>in Gift Cards and promotions (section 18), with a status of set up,<br>active or expired calculated from the dates.
A-<br>7	Manage<br>promotion<br>codes	Name, code, percentage or fixed amount, start and end date and<br>time, scope (all products, categories or products), usage limit,<br>minimum order and a calculated status. See section 18.
A-<br>8	View and update<br>orders	Every role sees the orders list. The admin picks a date and sees<br>the orders for that date sorted by slot time, and can filter by<br>Pickup or Delivery and by status. Each order opens with its<br>details: customer name, email and phone, items, taxes, delivery<br>fee, total, address (Delivery) or pickup slot, notes and history.<br>Status changes follow the allowed flow and use the customer-<br>facing names Received, Preparing, Ready for Pick up, Ready<br>waiting for delivery, On your way and Delivered; each change<br>sends the customer email automatically. Also the daily view and<br>sales report.
A-<br>9	Manage admins<br>and supervisors	The primary owner authorizes access: add, modify and<br>deactivate admins and supervisors by Google email, and<br>delegate this task to chosen admins with the users.manage


		toggle. Admins without it see the list of users read-only;<br>supervisors cannot see it. Each action needs a sign-in from the<br>last 15 minutes and is audit logged.
	Manage	The primary owner edits the toggle table (per supervisor, by<br>email) and can delegate this to chosen admins with
A-<br>10	supervisors and<br>permission<br>toggles	permissions.manage. Other admins see the table read-only with<br>every switch greyed out. A supervisor can only do what is<br>switched on. Changes take effect on the next request and are<br>audit logged.
A-<br>11	Primary owner<br>protection and<br>alerts	The primary owner decides who can authorize access, and sees<br>the list of all authorized users (email, name, role, status, last<br>sign-in, permissions) at /AdminCAS/users, as do other admins in<br>read-only mode. It is a protected admin account that cannot be<br>restricted, deactivated or deleted by anyone, and it always<br>receives an email when a profile is created, modified,<br>deactivated or reactivated,or whenpermissions change.
		Admins, and supervisors who have the terms.edit toggle
A-<br>12	Edit the Terms<br>and Conditions	switched on, can edit the text, preview it and publish it. Every<br>publish creates a saved version and an audit log entry. Without<br>the toggle the editor is hidden and the API returns 403.<br>Admins, and supervisors who have the privacy.edit toggle
A-<br>13	Edit the Privacy<br>Policy	switched on, can edit the text, preview it and publish it. Every<br>publish creates a saved version and an audit log entry. Without<br>the toggle the editor is hidden and the API returns 403. This<br>toggle is separate from terms.edit.
		Admins, and supervisors with seo.edit on, can set meta title,
A-<br>14	Manage SEO<br>fields	<br>meta description and slug for products, categories and the home<br>page, with character counters. Public pages use them for title,<br>description,canonical and social tags.
	Atlt	Admins, and supervisors with seo.generate on, enter a primary
A-<br>15	uo-compee<br>SEO with AI<br>(optional)	keyword, secondary keywords and a search intent, press Auto-<br>generate, review and edit the suggested text and meta fields,<br>then save. Nothingis saved orpublished bythe AI itself.
A-<br>16	Edit the footer<br>signature	Admins, and supervisors with settings.manage on, can change<br>the footer signature (default CAS Bakery 2027) in the settings<br>screen. It appears on the footer of every public page, is saved as<br>plain text of up to 100 characters, and each change is audit<br>logged.
		With the promotions.manage toggle, create a gift card for an
A-	Manage gift	<br>amount with a unique code and a validity in months or years, see
17	cards	its balance, status and history, and disable it. A used-up or<br>expired card is inactive. Gift cards are sold manuallybythe store


		outside the app (no online purchase and no tax calculated on the<br>sale); the admin issues the card after receiving payment. See<br>section 18.
		With the banners.manage toggle, create a banner with a text, an
A-<br>18	Manage banners	activation date and time and a deactivation date and time, and<br>see its status: set up, active or inactive. No more than 3 banners<br>can be active at the same time. See section 19.
A-<br>19	Edit the<br>welcome<br>banner	With the welcome.manage toggle, edit the welcome title and<br>message at the top of the home page body, see a preview and<br>save. Each change is audit logged. See section 20.
A-<br>20	Manage the<br>home photo<br>banner	With the photos.manage toggle, add up to 5 pictures with alt text,<br>reorder them and remove them. The pictures change every 7<br>seconds on the homepage. See section 20.
	Manage the	With the slots.manage toggle, create slots for delivery and for<br>pickup in a calendar (date, start, end), set how many deliveries or
A-<br>21	delivery and<br>pickup slot<br>calendar	pickups are available in each slot (capacity), repeat them weekly,<br>and edit the capacity or time, close, reopen or delete them at any<br>time. Open slots with places left appear at checkout for the<br>customer to choose;full slots are disabled. See section 8.
		With the emails.manage toggle, the Email handling section at<br>/AdminCAS/emails lists one template per status (Received,<br>Preparing, Ready for Pick up, Ready waiting for delivery, On your<br>way, Delivered, and the optional Picked up). The admin edits the
A-<br>22	Handle the<br>customer<br>emails	subject and text, uses the placeholders (customer name, order<br>number, order breakdown, fulfillment details, store name,<br>address and phone), sees a preview with sample data, restores<br>the default text, and switches a status email on or off (Received<br>is locked on). Every template must contain the customer name.<br>Without the toggle the section is hidden and the API returns 403.<br>Everychange is audited. See section 10.
		With the aboutus.manage toggle, add as many pictures as<br>wanted (JPG, PNG or WebP, up to 5 MB each) with alt text,
A-<br>23	Manage the<br>About Us page	reorder them and delete them. Replacing a picture uploads the<br>new one and then deletes the old one from Cloudinary. A text<br>card lets the admin write a title and a text, see a preview and<br>save. Without the toggle the section is hidden and the API returns<br>403. Everychange is audited. See section 21.
S-<br>1	Supervisor:<br>work within<br>granted access	A supervisor signs in with Google like other admins, sees only the<br>screens and actions switched on for them, and can never<br>manage users orpermissions.

5. Data model (PostgreSQL)
Conventions: BIGINT identity primary keys, money as integer cents (*_cents), rates NUMERIC(7,4), created_at and updated_at TIMESTAMPTZ on all tables, all text in English (no language columns), snake_case names.
admin_users	name (optional), email (unique, stored in lowercase),<br>google_sub (unique, nullable until the first Google sign-<br>in), role (admin, supervisor), is_primary_owner (boolean,<br>exactly one row is true, enforced by a partial unique<br>index; it is always an admin), is_active,<br>created_by_admin_id, last_login_at. No password<br>column exists. Deactivated, never deleted. The primary<br>owner (or a delegated admin, for supervisors) adds<br>accounts; the seed script creates the first admin as the<br>primaryowner;there is nopublic registration.<br>i
	admin_user_id, permission_key (from the fixed list in<br>Roles and permission toggles), is_allowed,
admin_permissions	updated_by_admin_id, updated_at. Unique on<br>(admin_user_id, permission_key). Missing rows use the<br>role default.
admin_sessions	session_id_hash (PK, SHA-256 of the 128-bit session ID;<br>the raw ID exists only in the cookie), admin_user_id,<br>csrf_token, recent_auth_at, created_at, last_seen_at,<br>expires_at, ip, user_agent. Rows are deleted at logout<br>and bythe cleanup job after expiry.
admin_audit_log	admin_user_id, action, entity_type, entity_id, old_value<br>(JSON), new_value (JSON), ip, user_agent, created_at.<br>Append-only; the application role can insert and read<br>only.
login_attempts	key_hash (hashed IP), attempts, window_start,<br>locked_until. Database-backed lockout and lookup rate<br>limits.
auth_nonces	nonce_hash (PK), expires_at (5 minutes), used_at. One-<br>time nonces for Google Sign-In replay protection.
categories	name (unique, English), slug (unique), image_url and<br>image_public_id (Cloudinary, one picture), sort_order,<br>is_published (default off), is_active (false means<br>archived), is_tax_exempt (boolean, default false; No tax<br>for every product of the category)
products	category_id, product_code (CAS-0007 style, derived from<br>the id,unique,never changes),name,brief_description,


	full_description, price_cents (> 0), image_url and<br>image_public_id (Cloudinary, one picture, required to<br>publish), warning_enabled, warning_message,<br>is_published (default off), sort_order, is_active (false<br>means archived). Text is English only. is_tax_exempt<br>(boolean, default false; the No tax mark, set with<br>taxes.manage). Price is always stored and shown without<br>taxes.
stock	product_id (PK), stock_mode (day, week, month, open),<br>stock_amount (empty when open), last_alert_level<br>(none, low, out), last_alert_period_key. The remaining<br>amount is calculated from orders and reservations<br>(section 17),so there is no counter that can drift.
stock_reservations	order_id, product_id, quantity, status (active, released,<br>committed), expires_at
taxes	name (unique), rate (0 to 100), scope_type (catalogue,<br>category, product), is_active. The tax_targets table links a<br>tax to its categories or products (tax_id, category_id or<br>product_id). Products and categories have an<br>is_tax_exempt flag (No tax).
delivery_zones /<br>delivery_zone_zips	zone: name, fee_cents, free_delivery_min_cents,<br>is_active. Postal codes: country_code (default US),<br>postal_code, zone_id; unique on (country_code,<br>postal_code).
discounts,<br>discount_categories,<br>discount_products	name, type (percentage, fixed), value, target_type (store,<br>category, product), starts_at, ends_at, is_active. Status<br>calculated from the dates
promotions	name (internal), code (unique, upper-case), type<br>(percentage, fixed), value, scope_type (all, category,<br>product), starts_at, ends_at, min_order_cents,<br>usage_limit, times_used, is_enabled. Scope rows in<br>promotion_categories and promotion_products. The<br>status (set up, active, expired) is calculated from the<br>dates.
gift_card_transactions	gift_card_id, type (issue, hold, redeem, release, restore,<br>adjust), amount_cents, order_id, admin_user_id,<br>created_at. Append-only ledger; the balance is the sum,<br>so it cannot drift.
gift_cards	code (unique, random, CAS-GC-XXXX-XXXX),<br>initial_amount_cents,validity_value and validity_unit


	(months or years), created_at, expires_at, note (internal),<br>is_enabled, created_by_admin_id. The balance is<br>calculated from gift_card_transactions. The sale itself is<br>not recorded in the app (manual sale, no tax fields); note<br>(internal)can hold a reference to it.
banners<br>home_photos	name (internal), text (plain text, up to 150 characters),<br>link_url (optional), starts_at, ends_at, is_enabled,<br>created_by_admin_id. The status (set up, active, inactive)<br>is calculated from the dates and the enabled switch.<br>image_url and image_public_id (Cloudinary, one picture),<br>alt_text (required, up to 120 characters), sort_order,<br>created_by_admin_id. At most 5 rows, enforced in a<br>transaction with a lock.
about_photos	image_url and image_public_id (Cloudinary, one picture<br>per row), alt_text (required, up to 120 characters),<br>sort_order, created_by_admin_id, updated_by_admin_id.<br>No maximum number of rows. When a picture is<br>replaced or deleted the old Cloudinaryasset is deleted.
fulfillment_slot_templates	fulfillment_type (pickup, delivery), day_of_week,<br>start_time, end_time, capacity, is_active. Separate<br>schedules per type.
fulfillment_slot_exceptions	date, fulfillment_type (null = both), is_closed, note
fulfillment_slots	The slot calendar. One row per dated slot:<br>fulfillment_type (pickup, delivery), slot_date, start_time,<br>end_time, capacity (integer 1 to 999, the number of<br>deliveries or pickups available in the slot; places left =<br>capacity minus non-cancelled orders in the slot),<br>is_open (the admin can close and reopen it), note<br>(internal, optional), template_id (set when generated by a<br>weekly pattern, otherwise empty), created_by_admin_id,<br>updated_by_admin_id. Unique on (fulfillment_type,<br>slot_date, start_time). Orders store slot_id plus<br>snapshots of date, start and end, so later edits never<br>change aplaced order.
orders	order_number (unique, with an unguessable random<br>suffix), customer name/email/phone, fulfillment_type,<br>slot_date, slot_start, slot_end, slot_template_id, address<br>fields, delivery_zone_id, subtotal_cents,<br>automatic_discount_cents, promotion_id,<br>promotion_code, promotion_discount_cents,


	taxable_base_cents, tax_total_cents, delivery_fee_cents,<br>total_cents, gift_card_id, gift_card_amount_cents,<br>amount_due_cents (total minus gift card, the amount<br>charged through Stripe), order_status, cancel_reason,<br>notes, terms_version_id and privacy_version_id (the<br>versions shown at checkout) checkout_attempt_key<br>(unique, makes a repeated start return the same order),<br>hold_expires_at (30 minutes after start),<br>payment_method_type (card, apple_pay, google_pay),<br>customer_name, customer_email, customer_phone,<br>billing address fields (street, city, state, postal code,<br>country; card payments only), delivery address fields<br>with delivery_country, delivery_same_as_billing<br>(boolean).
order_items	order_id, product_id, product_code and name<br>snapshots, unit_price_cents, discount_cents, quantity,<br>line_total_cents,discount_id,discount_name
order_taxes	order_id, tax_id, tax_name, rate, scope_type,<br>taxable_base_cents, amount_cents (snapshots, one row<br>per taxper order)
order_status_history	order_id, from_status, to_status, changed_by (admin id<br>or system), note, created_at
payments	order_id, stripe_payment_intent_id (unique),<br>amount_cents, currency (usd), status, stripe_fee_cents,<br>refund_type (client_less_fees, store_full),<br>refunded_amount_cents, stripe_refund_id, refunded_at,<br>failure_reason, paid_at
stripe_events	event_id (PK), type, processed_at. Makes the webhook<br>idempotent.
email_log	order_id, type, to_email, subject, body_html, status<br>(sent, previewed,failed),error,attempts
email_templates	status_key (received, preparing, ready_for_pickup,<br>ready_for_delivery, out_for_delivery, delivered,<br>picked_up; unique), subject, body (plain text with<br>placeholders), is_enabled (received is always true),<br>updated_by_admin_id, updated_at. Seeded with default<br>texts; the order email_log stores order_id and status_key<br>with a uniquepair so a status is emailed once.
settings	min_advance_days (2), max_advance_days (30),<br>cancellation_cutoff_days(1),store_timezone,


	default_free_delivery_min_cents, store_name,<br>contact_email. Also footer_signature (text, up to 100<br>characters, default CAS Bakery 2027, plain text only).<br>low_stock_threshold (10), all_products_image_url and<br>all_products_image_public_id (the See all Products<br>picture). welcome_title (up to 80 characters) and<br>welcome_message (up to 300 characters), plain text, for<br>the home page welcome banner. store_address (street,<br>city, state, postal code, country; shown in Pickup emails),<br>store_phone (optional). about_title (up to 80 characters)<br>and about_text (up to 5,000 characters), plain text with<br>paragraphs, for the About Us text card. opening_hours<br>(plain text up to 300 characters, optional, shown on the<br>About Uspage and used in the Bakerystructured data).
legal_pages	slug (unique: terms or privacy), current_version_id. One<br>row per legal page; the same two tables serve both<br>pages.
legal_page_versions	page_id, version_number, title, content (Markdown text,<br>maximum 50 KB), published_by_admin_id, published_at.<br>Append-only: every publish adds a row and old versions<br>are never edited, so any version can be restored by<br>publishingit again.
seo_entries	entity_type (product, category, page), entity_id (null for<br>pages), page_key (home, menu, about-us), slug (unique<br>per entity_type), meta_title (max 60), meta_description<br>(max 155), body_markdown (optional, max 20 KB,<br>rendered with the safe Markdown renderer),<br>schema_type (Product, Bakery, WebPage), noindex<br>(boolean), updated_by_admin_id, updated_at. Missing<br>rows fall back to the product or category name and<br>description.

Indexes: products(category_id, is_active), orders(order_number), orders(customer_email), orders(order_status), promotions(code), gift_cards(code), delivery_zone_zips(zip_code).
Stock and slot updates run in transactions with SELECT ... FOR UPDATE to prevent overselling and overbooking.
Promotion code times_used increases only when payment is confirmed, and a gift card balance is deducted only then.
Order lookup uses order_number plus lower(customer_email).
6. API contract (REST)
Base path /api/v1, HTTPS only. JSON. Amounts in integer cents. Admin routes need a valid session cookie (no tokens in headers or browser storage) and, for POST, PATCH and DELETE, the CSRF header described in section 12. Error format: { "error": { "code": "PROMOTION_EXPIRED", "message": "...", "details": [] } }. Status codes: 400 validation, 401, 403, 404, 409 conflict (stock, slot, status), 429 rate limit.
Public endpoints
GET	/categories	Published categories with picture, plus<br>allProductsCard(the See all Productspicture)
GET	/products, /products/:id	Published products of published categories,<br>optional filter ?category=slug; availability<br>label, applied automatic discount; exact<br>stock is shown onlybelow 10
GET	/fulfillment/dates?type=	Selectable dates within the window
GET	/fulfillment/slots?<br>type=&date=	Available slots for a date
POST	/delivery/check-zip	Returns zone and fee, or an error
POST	/checkout/quote	Full price breakdown without creating an<br>order
POST	/checkout/start	Re-validates, reserves stock and slot for 30<br>minutes, creates the pending order and the<br>Stripe PaymentIntent, returns the client secret<br>and expires_at. Idempotent on the checkout<br>attempt key. DELETE /checkout/start cancels<br>the hold(Edit or Cancel).
POST	/orders/lookup	order_number plus email. Generic 404 on<br>mismatch. Rate limited per IP and per order<br>number; returns minimal data (no full address<br>orphone).
POST	/orders/cancel	Client cancellation before the cutoff
GET	/legal/terms	Current published Terms and Conditions, with<br>version andpublish date. Cacheable.
GET	/legal/privacy	Current published Privacy Policy, with version<br>andpublish date. Cacheable.
GET	/site-info	Public store name,contact details and footer


		signature for the header and footer.<br>Cacheable.
GET	/banners	The banners that are active now (at most 3):<br>text and optional link. Cacheable for 60<br>seconds.
GET	/home-content	The welcome title and message and the home<br>photos (up to 5, in order, with picture URL and<br>alt text). Cacheable for 60 seconds.
GET	/about-us	The About Us text card, the pictures in order<br>(URL and alt text) and the store details.<br>Cacheable for 60 seconds.<br>i
POST	/webhooks/stripe	Signature verified, idempotent

Admin endpoints (/api/v1/admin)
Auth	GET /auth/nonce, POST /auth/google (receives the Google ID<br>token and the nonce, creates the session), POST /auth/logout,<br>POST /auth/logout-all, GET /auth/me (returns the admin and<br>the CSRF token)
Users and roles (admin)	GET /users (list of authorized users with last sign-in): any<br>admin, read-only; supervisors get 403. POST /users (add an<br>email with role admin or supervisor) and PATCH /users/:id<br>(modify, deactivate, reactivate): the primary owner, or an<br>admin with the delegated users.manage toggle (supervisors<br>only for delegates). Everyone else gets 403<br>PERMISSION_DENIED. Creating or changing an admin, and<br>granting or removing delegation, is for the primary owner only<br>(403 PRIMARY_OWNER_ONLY). Any request that would<br>restrict, change or deactivate the primary owner returns 403<br>PRIMARY_OWNER_PROTECTED. There is no delete endpoint<br>for users.
Permissions (admin)	GET /permissions (list of permission keys) and GET<br>/users/:id/permissions: any admin, read-only. PUT<br>/users/:id/permissions (set the toggles for one person): the<br>primary owner, or an admin with the delegated<br>permissions.manage toggle (supervisors only). Delegating<br>users.manage or permissions.manage to an admin is for the<br>primary owner only (403 PRIMARY_OWNER_ONLY). GET<br>/auth/me returns the current permissions so the UI hides or<br>greys out what is not allowed.


Audit log (admin)	GET /audit-log (paginated,filter byadmin,action,date)
Catalog	GET, POST, PATCH /categories (including publish toggle and<br>picture); GET, POST, PATCH /products (including publish<br>toggle, warning settings and stock mode); POST<br>/categories/:id/image, POST /products/:id/image and POST<br>/all-products-card/image (replace the single Cloudinary<br>picture). Requires inventory.manage. Details in section 17.
Stock	GET /stock, PATCH /stock/:productId (stock mode and<br>amount;requires inventory.manage)
Taxes and delivery<br>zones	GET, POST, PATCH on /taxes (including scope_type and target<br>ids; needs taxes.manage), PATCH /products/:id/tax-exempt<br>and PATCH /categories/:id/tax-exempt (the No tax mark; needs<br>taxes.manage), GET /taxes/uncovered (active products with no<br>applicable tax and not marked No tax; needs taxes.manage),<br>GET, POST, PATCH on /delivery-zones (with ZIP management;<br>needspricing.manage)
Gift Cards and	GET, POST, PATCH /promotions (promotion codes with their<br>category and product scope); GET, POST, PATCH /gift-cards
promotions<br>(promotions.manage)	and GET /gift-cards/:id/transactions; GET, POST, PATCH<br>/discounts (automatic discounts). Requires<br>promotions.manage. Details in section 18.
	GET, POST, PATCH, DELETE /banners. A save that would make
Banners	more than 3 banners active at the same time returns 409
(banners.manage)	BANNER_LIMIT_REACHED. Requires banners.manage. Details<br>in section 19.
	GET, PUT /home/welcome (title and message;
Home page<br>(welcome.manage,<br>photos.manage)	welcome.manage). GET /home/photos, POST /home/photos<br>(upload a picture with alt text), PATCH /home/photos/:id (alt<br>text, position), DELETE /home/photos/:id (photos.manage). A<br>sixth picture returns 409 HOME_PHOTO_LIMIT_REACHED.<br>Details in section 20.
	GET /email-templates, GET /email-templates/:statusKey,<br>PUT /email-templates/:statusKey (subject, body, is_enabled; a<br>body without {customer_name} returns 400
Email handling<br>(emails.manage)	TEMPLATE_MISSING_CUSTOMER_NAME; Received cannot be<br>switched off), POST /email-templates/:statusKey/preview<br>(renders with sample data), POST /email-<br>templates/:statusKey/reset (restores the default text). Without<br>emails.manage theyreturn 403. Details in section 10.
About Us page<br>(aboutus.manage)	GET /about (text card and pictures), PUT /about/text (title and<br>text),GET /about/photos,POST /about/photos(upload a


	picture with alt text), PATCH /about/photos/:id (alt text,<br>position), POST /about/photos/:id/image (replace the picture:<br>the new one is uploaded and saved first, then the old<br>Cloudinary asset is deleted), DELETE /about/photos/:id<br>(deletes the row and the Cloudinary asset). Without<br>aboutus.manage theyreturn 403. Details in section 21.
Slots and settings	Slot calendar (slots.manage): GET /slots?type=&from=&to=<br>(slots of a date range with booked count), POST /slots (create<br>one slot, or repeat weekly until a chosen date), PATCH<br>/slots/:id (date, time, capacity, open or closed), DELETE<br>/slots/:id. Changing the time or deleting a slot that has active<br>orders returns 409 SLOT_HAS_ORDERS; a capacity below the<br>booked count returns 409 SLOT_CAPACITY_BELOW_BOOKED.<br>Also GET, POST, PATCH /slot-templates (weekly patterns); GET,<br>POST, DELETE /slot-exceptions; GET, PATCH /settings. Without<br>slots.manage the slot endpoints return 403. PATCH /settings<br>can change footer_signature (settings.manage permission,<br>audited).
Terms (terms.edit)	GET /terms (current text), GET /terms/versions, PUT /terms<br>(publish a new version; body with title and content), POST<br>/terms/restore/:versionId. Requires the terms.edit permission;<br>othersget 403.
	GET /privacy (current text), GET /privacy/versions, PUT /privacy
Privacy (privacy.edit)	(publish a new version), POST /privacy/restore/:versionId.<br>Requires theprivacy.editpermission;othersget 403.
SEO (seo.edit,<br>seo.generate)	GET /seo/:entityType/:entityId, PUT /seo/:entityType/:entityId<br>(save fields; seo.edit), POST /seo/generate (AI suggestion;<br>seo.generate). Both return 403 without the permission. The<br>public product, category and page endpoints return the saved<br>SEO fields.
Orders	GET /orders?date=&type=&status= (the orders of a date sorted<br>by slot time, for every role with orders.view), GET /orders/:id<br>(full details), PATCH /orders/:id/status (sends the status<br>email), POST /orders/:id/cancel, GET /orders/:id/emails,<br>POST /orders/:id/emails/:statusKey/resend
	GET /orders/daily?date=&type=, GET /reports/daily-summary?
Reports	from=&to=, GET /reports/sales?from=&to=&groupBy=day,<br>GET /reports/export (CSV)

Quote request example: { "items": [{ "productId": 1, "quantity": 2 }], "promotionCode": "SWEET10", "giftCardCode": "CAS-GC-7K4M-92QH", "fulfillment": { "type": "delivery", "country": "US", "postalCode": "33101", "slotId": 4, "date": "2027-01-10" } }. Response: lines
(unit prices without taxes), subtotalCents, automaticDiscountCents, promotionDiscountCents, taxableBaseCents, taxes[{name, rate, amountCents}] (one entry per tax name), taxTotalCents, deliveryFeeCents, totalCents, giftCardCents, amountDueCents, currency "usd".
Daily views default to the scheduled date (slot_date) with dateBasis=scheduled|created. Revenue counts only paid orders that are not cancelled, expired or refunded. The server never trusts prices sent by the client.
7. Order status flow
pending_payment	Both	Order created, stock and slot reserved, waiting for<br>Stripe
paid	Both	Webhook confirmed payment, stock committed<br>Customer-facing name: Received. The confirmation<br>email is sent.
preparing	Both	The bakery is making the order Customer-facing name:<br>Preparing.
ready_for_pickup	Pickup	Ready to collect Customer-facing name: Ready for Pick<br>up.
ready_for_delivery	Delivery	Packed, waiting for the driver Customer-facing name:<br>Readywaitingfor delivery.
out_for_delivery	Delivery	On its way Customer-facing name: On your way.
picked_up	Pickup	Final: customer collected the order Final status for<br>pickup after the customer collects the order; no email<br>is required.
delivered	Delivery	Final: order reached the customer Customer-facing<br>name: Delivered.
cancelled_by_client	Both	Cancelled at the customer request
cancelled_by_store	Both	Cancelled by the bakery, with a reason
expired	Both	Payment window ended without payment (system)
refunded	Both	Payment refunded through Stripe

Pickup: pending_payment, paid, preparing, ready_for_pickup, picked_up.
Delivery: pending_payment, paid, preparing, ready_for_delivery, out_for_delivery, delivered.
pending_payment to paid: Stripe webhook only. pending_payment to expired: system. pending_payment to cancelled_by_client: customer.
paid or preparing to cancelled_by_client or cancelled_by_store: client (within cutoff) or admin with a reason. Ready or out-for-delivery orders can be cancelled by the store only.
Any cancelled paid order moves to refunded after the Stripe refund.
The server enforces the fulfillment type. Invalid moves return 409 INVALID_STATUS_TRANSITION. Every change is stored in order_status_history.
Cancelled orders free their slot capacity. Returning stock to the shelf is the admin choice.
Scheduling and cancellation
Slots are fully customizable by the admin (start, end and capacity) and separate for pickup and delivery. The capacity is the number of deliveries (for a delivery slot) or pickups (for a pickup slot) the admin allows in that time slot: one order uses one place.
Closures and holidays are set as slot exceptions.
Slot calendar: authorized admins open /AdminCAS/slots, which shows a calendar (month and week views) with separate Delivery and Pickup tabs. Each slot is a block on its day showing start, end, capacity and how many are booked.
Creating: press a day or the Add slot button and choose the type (delivery or pickup), date, start, end and the capacity (how many deliveries or pickups are available in that time slot, a whole number from 1 to 999), with an optional internal note. A Repeat weekly option creates the same slot, with the same capacity, on the same weekday until a chosen end date; each created slot is then independent and can be edited alone. Weekly patterns (slot templates) remain available as a faster way to fill the calendar.
Changing: an authorized admin can edit the date, time or capacity of a slot at any time (for example raise it from 3 to 6 deliveries or lower it), close it (customers can no longer book it, existing orders stay) and reopen it, or delete it. A slot with active orders cannot be deleted or have its time changed (409 SLOT_HAS_ORDERS) and its capacity cannot go below the number already booked (409 SLOT_CAPACITY_BELOW_BOOKED); the admin cancels or moves those orders first. Closing is always allowed. Each calendar block shows booked and capacity, for example 2 / 5.
Access: one permission toggle, slots.manage, controls all of this. Admins always have it; a supervisor has it off by default and an admin can switch it on per person. The server checks it on every request, without it the calendar is hidden and the API
returns 403, and every create, edit, close, reopen and delete is written to admin_audit_log.
 What the customer sees: at checkout, after choosing pickup or delivery, the date picker shows the days inside the booking window and the customer picks a day, then one of the times for that day. A slot whose booked count has reached its capacity shows as Full and cannot be chosen; closed or past slots are not shown. If a day has no open slot with places left (no slots were created for it, they are closed, or all are full), the time list is replaced by the message No availability for this day, no time can be selected and the customer is invited to choose another day. Days with no availability are also marked as unavailable in the date picker. If the last place of the chosen day is taken while the customer is on the page, the same message appears and the selected time is cleared. Pickup and delivery show their own slots. The server re-checks the places left with a lock when the order is created and answers 409 if the last place was taken or the slot was closed meanwhile.
Live changes: edits in the calendar apply to checkout immediately and never change an order already placed, because the order keeps its own snapshot of date, start and end. If no slot is open for a type, checkout shows a clear message that no times are available.
Booking window in calendar days, evaluated in the store time zone: earliest today + 2, latest today + 30. Both values are admin-editable in settings.
Availability = slot capacity minus non-cancelled orders in that slot. Re-checked with a lock when the order is created.
Slot reservation uses the same 30-minute window as stock.
Client cancellation (order lookup page) is allowed only in pending_payment or paid, and only until the cutoff: cancellation_cutoff_days (default 1 day before the slot date, admin-editable). After that, the page shows store contact details.
Client cancels before the<br>cutoff	Amount paid minus the actual Stripe fee (refund_type<br>client_less_fees)
Client cancels after the<br>cutoff	Not possible online. No refund.
Store cancels a paid order	Full amount paid, including fees (refund_type store_full)
pending_payment or expired	Nothing charged, nothing to refund

The Stripe fee comes from the payment balance transaction. The refund policy is shown at checkout and the customer must accept it.
9. Stripe payments and refunds
Approach: Stripe Elements embedded in our own checkout page (no redirect to a hosted page), USD, test mode. The Payment Element shows the card fields (card number, expiry date, security code) and the Express Checkout Element shows Apple Pay and Google Pay; other payment methods are disabled. Card data is typed into Stripe fields and never reaches our server. An order is paid only after the verified webhook.
Quote: the frontend calls POST /checkout/quote whenever the cart, fulfillment, slot or delivery address changes, and shows the breakdown.
Start payment: when the customer finishes the contact, fulfillment and address steps, POST /checkout/start re-validates items, promotion code, gift card, delivery address, slot and window in one transaction, locks and reserves stock and slot for 30 minutes, creates the order (pending_payment) with item and tax snapshots and a pending payment, creates the Stripe PaymentIntent for amount_due_cents with metadata.order_id and an idempotency key, and returns the client secret and the hold expiry time (expires_at).
Amount: Stripe receives one amount, amount_due_cents, not line items. It must equal the amount shown on screen or the request fails. The itemized breakdown (products, discounts, each tax name, delivery fee, total, gift card, amount due) is kept in our order snapshot and shown on the review step, the confirmation page and the confirmation email. If the amount due is zero, no PaymentIntent is created and the order is marked paid in the same transaction.
Confirmation and return: the customer presses Pay and the frontend calls stripe.confirmPayment. If the bank asks for extra verification (3D Secure), Stripe shows its own verification window and then returns to /order/success with the order number. The success page only displays status and polls until the webhook confirms.
Webhook (raw body, signature verified, duplicates ignored via stripe_events): payment_intent.succeeded marks the order paid, commits stock, increments promotion code use, commits the gift card hold, saves stripe_fee_cents, and sends emails. payment_intent.payment_failed stores the reason and keeps the hold so the customer can try again until it expires. payment_intent.canceled and the hold expiry mark the order expired and release stock, slot and the gift card hold. charge.refunded marks the payment and order refunded.
Expiry: the hold lasts 30 minutes from POST /checkout/start. A cleanup job every 5 minutes plus lazy cleanup on requests cancels the PaymentIntent and releases expired reservations.
Checkout timer: the checkout page shows a visible countdown (mm:ss) of the 30minute hold on stock and slot, from the expires_at value. At 5 minutes left it turns to a warning. At zero, Pay is disabled, the hold is released, a message says the time ran out, and a Start again button returns to the cart with all items kept. The server enforces the expiry; the countdown is only a display.
Payment errors: a declined card, insufficient funds, wrong card details or a failed wallet payment show a clear English message under the payment form, never a raw Stripe error, and the customer can correct the details or choose another method while the hold lasts. Extra bank verification (3D Secure) opens in Stripe verification window; if it fails or is closed, the customer returns to the payment step with a message and can retry. Network errors show a Try again message and never mark the order paid.
Loading state: after Pay is pressed, the Pay button is disabled and shows Processing, the form fields are locked, and a short message asks the customer not to close or refresh the page. The state ends only when Stripe answers or an error is shown.
Double-click protection: the Pay button is disabled on the first press. The frontend sends one checkout attempt key (a random value created when the payment step opens). The server has a unique constraint on that key, so a repeated POST /checkout/start returns the same order and PaymentIntent instead of creating a second one, and Stripe requests use the order id as the idempotency key. Pressing Pay twice, a double-tap, a refresh or a retry after a timeout can never create two orders or two charges.
Edit from the summary: the final summary has an Edit link that returns to the cart. Going back to the cart or changing any step cancels the open PaymentIntent and releases the hold; a new one is created when the customer continues. Apple Pay needs the site domain registered with Stripe, and the domain must be HTTPS (verify for the pages.dev address and any later custom domain).
Refunds use the Stripe refunds API with an idempotency key. If the call fails, the payment is flagged refund_failed and the admin is alerted.
Only the verified webhook can make an order paid. Secret keys live only in backend/.env.
10. Email
Nodemailer with SMTP using the dedicated mailbox. All sending logic lives in one emailService module. All templates are in English.
Every email is stored in email_log in all modes. A failed email never blocks an order; it is retried.
EMAIL_MODE=log: nothing sent, emails previewed in the admin order detail (Emails tab). EMAIL_MODE=smtp: all emails sent. EMAIL_MODE=hybrid (deployed default): only addresses in EMAIL_TEST_ALLOWLIST are sent, others are previewed. Local development uses smtp.
Status emails: every status change made in the admin dashboard sends one email to the customer automatically: Received (when payment is confirmed), Preparing, Ready for Pick up, Ready waiting for delivery, On your way and Delivered. Pickup orders use Received, Preparing and Ready for Pick up; delivery orders use Received, Preparing, Ready waiting for delivery, On your way and Delivered. Cancellation and refund emails keep working as before.
Customer name: every status email greets the customer by name (the name given at checkout).
Received email: sent automatically with the order confirmation. It shows the full breakdown of the purchase, a thank you for the business, and the fulfillment details. For Delivery it shows the delivery address and the delivery date and time. For Pickup it never shows the customer address; it shows the pickup date and time and the address of the bakery.
One email per status: the email log stores the order and the status, so a status is never emailed twice for the same order, even if an admin changes the status back and forth or two admins click at once. An admin with emails.manage can press Resend on an order email.
Email handling: a dashboard section at /AdminCAS/emails, controlled by the emails.manage toggle, where the admin edits the subject and the text of the email for each status from an editable template, sees a preview with sample data, restores the default text, and can switch a status email off (Received is locked on).
Template placeholders: the editor offers {customer_name}, {order_number}, {order_breakdown}, {fulfillment_details}, {store_name}, {store_address} and {store_phone}. {customer_name} is required in every template and a save without it is rejected. {order_breakdown} and {fulfillment_details} are filled by the server (the delivery or pickup block depends on the order). The text is plain text with line breaks; raw HTML is not allowed and every inserted value is escaped.
Failures: a failed email never blocks or undoes the status change. It is logged, retried, and shown in the order Emails tab.
Preview is admin-only. A guest preview link appears only in log mode and needs order number plus email.
<u>paid</u> Received: order confirmation with the full breakdown
	(products, discounts, each tax, delivery fee, total, gift card,<br>amount due), the date and time, a thank you, and either the<br>delivery address (Delivery) or the pickup date, time and the<br>bakeryaddress(Pickup). Admin receives a newpaid order alert
ready_for_pickup	Ready for Pick up: sent when the order is ready, with the pickup<br>date,time and the bakeryaddress
ready_for_delivery	Ready waiting for delivery: sent when the order is packed and<br>waitingfor the driver
out_for_delivery	On your way: sent when the order leaves for delivery
picked_up / delivered	Delivered: thank you message. Picked up (pickup orders) sends<br>no email unless the admin turns its optional template on
cancelled_by_client /<br>cancelled_by_store	Cancellation notice with reason and refund info
refunded	Refund confirmation
Low stock and out of<br>stock alert	Sent to ADMIN_NOTIFY_EMAIL (English) once when a product<br>goes below 10 available and once when it reaches 0; it is not<br>sent again until stock recovers or a newperiod starts<br>i  i
Profile change alert	Sent to the primary owner for any profile creation, modification,<br>deactivation, reactivation, role or permission change, and<br>blocked attempts to change theprimaryowner

11. Frontend spec (React with Vite)
Tooling: React, Vite (vite.config.js sets envPrefix to REACT_APP_), Tailwind CSS, React Router, cart in React Context persisted in localStorage. Brand colors and fonts are defined below and live in the Tailwind theme config; the logo asset is cas-bakery-logo.
Brand colors and fonts
The site palette is fixed as five CSS variables, defined once in styles/index.css under :root and mapped to Tailwind theme colors in tailwind.config.js (bg, surface, cta, badge, text). Components use these tokens and never hard-coded hex values.
:root { --bg: #FDF8FA; --surface: #E8F2EA; --cta: #84A98C; --badge: #84A98C; --text: #2D2123; }
--bg (#FDF8FA): page background of every public page and the admin area. --surface (#E8F2EA): cards, product and category cards, panels, tables, dialogs, the cookie panel and the checkout summary. --cta (#84A98C): primary buttons (Add to Cart, Pay, Save, Publish), selected tabs and links in the header, focus rings. --badge (#84A98C): badges
such as the cart count, Only N available, and the status chips. --text (#2D2123): all body text, headings and icons.
Contrast rule: text on --cta and --badge is --text (#2D2123), about 6:1, which passes AA. White text on #84A98C is only about 2.6:1 and must not be used. --text on --bg and on -- surface passes AAA. Because --cta and --badge share one color, a badge on a button or the Out of stock state also needs a text label and a border, never color alone.
Interaction states use the exact shades below, not opacity, so they are identical in every browser. Error and warning states (declined card, low stock, hold countdown warning) keep their own accessible red and amber and are not part of the brand palette. The palette is tested at the three views and with the contrast checks in the Playwright suite.
Shades derived from --cta (#84A98C), added to :root and to the Tailwind theme: --ctahover: #7B9D82; --cta-pressed: #73937A; --cta-pressed-border: #5F7D66; --cta-disabled: #CDD8CE; --cta-disabled-text: #6E6467; --focus-ring: #2D2123.
How they are used: Hover (#7B9D82) is the button, selected tab and link background while the pointer is over it, and also when it has keyboard focus. Pressed (#73937A) is the background while the button is held down, with a 2 px inset border of #5F7D66 so the change is visible even though the two greens are close. Disabled (#CDD8CE with #6E6467 text) is used for Pay before the form is valid, locked read-only switches and buttons while Processing; disabled controls also show a not-allowed cursor and are never relied on by color alone (the label or helper text explains why). Focus ring: every focusable control shows a 2 px #2D2123 outline with a 2 px offset in the page background, on top of its state color.
Checked contrast of --text (#2D2123) on each state: normal #84A98C 5.9:1, hover #7B9D82 5.2:1, pressed #73937A 4.6:1, all AA (4.5:1 or more). Disabled text #6E6467 on #CDD8CE is 3.9:1, above the 3:1 used for disabled controls. The focus ring #2D2123 on -- bg is 14.8:1 and the pressed border #5F7D66 on --bg is 4.3:1, both above the 3:1 needed for non-text parts. Components must use these tokens only; Playwright checks the computed colors of the Pay button in the normal, hover, pressed and disabled states.
Font pairing: headings use Playfair Display (a warm, classic serif, weights 600 and 700) and body text, buttons, forms, tables and the admin area use Inter (a clean, very readable sansserif, weights 400, 500 and 600). The serif gives the bakery a handmade, welcoming feel; the sans-serif keeps prices, forms and the checkout clear. Both are open source (SIL Open Font License) and free for commercial use.
Where each is used: Playfair Display for the store name in the header, the welcome banner title, page titles (h1 and h2), category card names and the About Us title. Inter for
everything else: product names and descriptions, prices, buttons, tabs, form fields, dialogs, emails shown on screen, the cookie panel and all /AdminCAS screens. Product prices use Inter with tabular numbers so amounts line up.
Delivery: the fonts are self-hosted from the npm packages @fontsource/playfair-display and @fontsource-variable/inter, imported in styles/index.css, so no request goes to Google Fonts. This keeps the Content-Security-Policy strict (font-src falls back to self), avoids sending visitor IPs to a third party and needs no cookie consent. Only the latin subset and the used weights are loaded, with font-display: swap, and the body font file is preloaded in index.html.
Tokens: tailwind.config.js defines fontFamily.heading as Playfair Display, Georgia, serif and fontFamily.body as Inter, system-ui, sans-serif, with the fallbacks used until the font loads. Sizes use a simple scale (body 16 px, small 14 px, h2 28 px, h1 36 px on desktop and about 80 percent of that on a portrait phone) with a line height of 1.5 for body text and 1.2 for headings. Body text is never smaller than 14 px, so it stays readable and passes the touch and contrast rules above.
Email: status emails use a web-safe stack (Georgia for headings, Arial for body) because mail apps do not load custom fonts.
Folder structure (frontend/)
Folder or file<br>public/images	Contents<br>Static site images (hero, placeholders)
public/logos	Logo files. Use the stored cas-bakery-logo asset for the public header.
component/	All reusable .jsx components
layout/AppLayout.jsx	Public layout: header (logo and store name, and tabs that<br>depend on the page: About Us, Orders and Shopping cart on<br>the home page; Home, Products, Cart and Orders on every<br>other page; the tab of the current page is clearly highlighted),<br>body (page outlet) and footer (Terms and Conditions link,<br>PrivacyPolicylink,About Us link,editable signature)
pages/	All .jsx pages: pages/public and pages/AdminCAS
styles/	All .css or Tailwind files (index.css, tokens)
api/, context/, hooks/,<br>routes/,utils/	API client, CartContext/AuthContext, hooks, route definitions<br>and ProtectedRoute,helpers
Root files	index.html, App.jsx, main.jsx, vite.config.js, tailwind.config.js,<br>postcss.config.js,.env, package.json,functions/api/[[path]].js


Folder or file<br>There is no src/ fo<br>Public routes<br>Route	Contents<br>(Cloudflare Pages Function proxy), public/_headers (security<br>headers)<br>lder: the folders sit directly inside frontend, as requested.<br>Page
/	Home: up to 3 moving banners at the top, then the header with the tabs<br>About Us, Orders and Shopping cart, the welcome banner, the photo<br>banner (up to 5 pictures, one change every 7 seconds) and the<br>catalogue cards (See all Products and the published categories). See all<br>Products opens /menu, a category card opens /menu?category=slug.<br>Details in section 20
/menu	Products page (catalog with product cards). A card row at the top shows<br>See all Products and every published category card; the selected one is<br>clearly highlighted. /menu shows the whole catalogue (See all Products<br>selected); /menu?category=slug shows only that category and a<br>heading with its name and number of products. The visitor can press<br>another category card or See all Products without going back. An<br>unknown or unpublished slug shows the whole catalogue with a notice.<br>Eachproduct card has aquantitybox and Add to Cart
/product/:id	Product detail: picture, product code, name, price, brief and full<br>description, stock message, quantity box and Add to Cart (same<br>behavior as the menu card)
/cart	Cart: item list with quantity controls and Remove, prices without taxes,<br>promotion code andgift card fields,Paybutton
/checkout	Checkout in steps: contact, Pickup or Delivery with slot, delivery<br>address, payment method (embedded Stripe form), review summary<br>with Edit link and refund policy checkbox, then Pay. Shows the hold<br>countdown
/order/success	Polls until paid, then shows summary
/order/expired	Shown when the 30-minute hold ends or the payment window expires:<br>the cart is kept and the customer can start again
/order/lookup	Order lookup, status timeline, Cancel button when allowed
/about-us	About Us page: a gallery of the pictures the admin uploaded (any<br>number, in the admin order, each with its alt text), a text card with the<br>title and text the admin wrote, the store details (address, phone, email,<br>opening information from settings) and a note that gift cards are<br>available and must be requested from the store directly (no online<br>purchase). Content is managed in /AdminCAS/about(section 21)


	Terms and Conditions (reads the published text from the database);
/terms	linked from the footer of every page and from the checkout refund<br>policycheckbox
/privacy	Privacy Policy (reads the published text from the database); linked from<br>the footer of every page and from the checkout form

Admin routes (session required)
/AdminCAS/login	Login: a single Sign in with Google button, no password<br>form
/AdminCAS	Dashboard: today orders by status
/AdminCAS/orders,<br>/AdminCAS/orders/:id	Orders: choose a date and see its orders sorted by slot<br>time, filter by Pickup or Delivery and by status, open an<br>order for its full details, change the status (Received,<br>Preparing, Ready for Pick up, Ready waiting for delivery, On<br>your way, Delivered), see the emails sent, cancel and<br>refund. Every role can see the list; status changes follow<br>orders.update_status
/AdminCAS/daily	Daily view and sales report, CSV export
/AdminCAS/inventory	See all Products card (picture only) as parent of the<br>category cards, each category card as parent of its product<br>cards, with publish toggles and stock. Requires<br>inventory.manage. Product forms include the SEO panel<br>(see section 15). Details in section 17.
/AdminCAS/taxes,<br>/delivery-zones	Taxes and zones with ZIPs
/AdminCAS/promotions	Gift Cards and promotions: tabs Promotion codes, Gift<br>cards and Automatic discounts, each with a list, a status<br>and a Create button that opens a template. Requires<br>promotions.manage. Details in section 18.
/AdminCAS/banners	Banners: list with status, a Create button that opens a<br>template, and a preview of the moving text. Requires<br>banners.manage. Details in section 19.
	Home page content: a Welcome banner panel (title and<br>message with a preview; requires welcome.manage) and a
/AdminCAS/home	Photo banner panel (upload up to 5 pictures with alt text,<br>order and remove; requires photos.manage). A user with<br>onlyone toggle sees onlythatpanel. Details in section 20.


/AdminCAS/slots, /settings	Slots: a calendar with separate Delivery and Pickup views to<br>create, edit, close and delete slots (requires slots.manage);<br>also weekly patterns and closures. Settings: advance days,<br>cutoff,time zone,store name and the footer signature
/AdminCAS/users	Manage users: list of authorized users with email, name,<br>role, status (active or deactivated), last sign-in and<br>permissions summary. The primary owner and delegated<br>admins can add a Google email with a role, modify and<br>deactivate (delegates: supervisors only). Other admins see<br>the same list read-only, with the action buttons greyed out.<br>Supervisors do not see this screen.
/AdminCAS/permissions	Toggle table: one row per supervisor (email), one switch per<br>permission. The primary owner and admins with<br>permissions.manage can edit it. Other admins see it read-<br>only with every switch greyed out. The primary owner can<br>also delegate users.manage and permissions.manage to an<br>admin here. Theprimaryowner row is shown as locked.
/AdminCAS/terms	Terms editor: Markdown text, preview, publish, version<br>history and restore. Visible only with the terms.edit<br>permission.
/AdminCAS/privacy	Privacy Policy editor: Markdown text, preview, publish,<br>version history and restore. Visible only with the privacy.edit<br>permission.
/AdminCAS/emails	Email handling: one editable template per status with<br>subject, text, placeholders, preview, restore default and an<br>on or off switch. Requires emails.manage. Details in<br>section 10.
/AdminCAS/about	About Us page: add, reorder, replace and delete pictures<br>with alt text, and edit the text card with a preview. Requires<br>aboutus.manage. Details in section 21.
/AdminCAS/audit	Audit log (admin only)

The /AdminCAS path is not security: protection comes from the server-side session, role checks and rate limiting on the server.
Main components: Header, ProductCard, CategoryFilter, CartDrawer, QuantityInput, PromotionCodeInput, GiftCardInput, FulfillmentSelector, ZipChecker, SlotPicker, PriceSummary, OrderStatusTimeline, ProtectedRoute, AdminTable, FormField, Toast, ErrorBoundary. Inventory: AllProductsCard, CategoryCard, ProductCard, ProductForm, WarningDialog, StockBadge. Promotions: PromotionForm, GiftCardForm, StatusBadge. Banners: BannerStrip, BannerForm. Cart and checkout: CartBadge, CartDialog (Add More, Clear cart, Pay), ConfirmDialog,
CheckoutSteps, ContactForm, AddressForm (with autocomplete), PaymentForm (Stripe Payment Element and Express Checkout Element), HoldTimer, ReviewSummary, PaymentError.

The UI never calculates totals; it displays /checkout/quote results.
All interface text, messages and error codes are in English. Error codes map to clear English messages.
Date picker allows only today + 2 to today + 30 and marks days without any open slot with places left as unavailable; choosing such a day shows No availability for this day instead of the time list; full slots are disabled.

Cart stores product IDs and quantities and is re-validated on load.
Cart tab: the header Cart tab always shows a count badge with the number of items (sum of quantities); it updates at once when an item is added, changed or removed, and is announced to screen readers. The cart lives in localStorage and is revalidated on load.
Add confirmation dialog: after Add to Cart succeeds, a dialog offers Add More (back to the catalogue, cart kept), Cancel and Pay (to the checkout). Cancel never deletes by itself: it opens a second dialog, Remove all items from your cart?, with Yes (empties the cart and returns to the catalogue) and No (keeps the cart and closes it). The dialog is keyboard accessible, closes with Escape like No and has buttons of at least 44 px.
Checkout steps and address forms: contact, fulfillment, delivery address, payment, review. Billing and delivery address forms use address autocomplete (Stripe Address Element), a country dropdown, and require number and street, city, state or region, postal code and country, plus phone and email. The country list is not limited to one country; a delivery address must match an active delivery zone (country and postal code). Same as billing is offered only with card payments; with Apple Pay or Google Pay only the delivery address is asked.
Payment form states: Pay is enabled only when every required field is valid, the Stripe fields are complete and the refund policy checkbox is ticked. It shows Processing while the payment runs and then ends in the confirmation page or a clear error with a retry. The UI never calculates totals and never sees card data.
Hold countdown: shown from the payment step, see the Stripe section. At zero the checkout locks and offers Start again.
Mobile-first and responsive in desktop, landscape phone and portrait phone views (see Responsive design), accessible forms, clear English labels. The cart and the cookie choice (cas_cookie_preferences) are stored in localStorage; nothing else is stored in localStorage or sessionStorage, and the admin session is never exposed to JavaScript.
Page layout and Terms and Conditions
Every public page, and the admin login page, uses the same three parts: a header with the logo and the store name (the cas-bakery-logo asset stored in public/logos; the name comes from settings.store_name) plus navigation, a body where the page content renders, and a footer. The admin screens after sign-in (the dashboard and everything under /AdminCAS) use their own layout with a side menu and do not show the public header and footer.
The footer contains a Terms and Conditions link to /terms, a Privacy Policy link to /privacy, the About Us link and an editable signature line (default CAS Bakery 2027). The signature is plain text edited by an admin in /AdminCAS/settings and stored in settings.footer_signature; it is rendered as text, never as HTML. The checkout refund policy checkbox links to /terms and the customer form links to /privacy.
The Terms and Conditions and Privacy Policy texts are stored in Neon (the same PostgreSQL database, tables legal_pages and legal_page_versions). They are not files in the frontend, so admins can change them without a new deploy.
Editing: the editors at /AdminCAS/terms and /AdminCAS/privacy work with Markdown text, a live preview, a Publish button and a version history with Restore. A publish always creates a new version; nothing is overwritten.
Safe rendering: the page renders Markdown with a renderer that does not allow raw HTML or scripts (no dangerouslySetInnerHTML); links are limited to http, https and mailto. The server also rejects content above 50 KB.
Access control: terms.edit and privacy.edit are two separate toggles in the permissions table. Admins always have both; a supervisor has both off by default and an admin can switch each one on or off independently. The server checks them on every request and the editor and menu item are hidden without them. Reading /terms and /privacy is public.
Audit and records: each publish or restore of the Terms or the Privacy Policy writes admin_audit_log (who, which page and version, time, IP) and sends the profilechange style alert to the primary owner by email. The order stores terms_version_id and privacy_version_id, so the versions shown at checkout can always be recalled later.
If no version has been published yet, the seed script creates a first placeholder version of each page marked as a draft text to be reviewed.
Privacy Policy content should match what the app really does: guest order data (name, email, phone, address) kept for 24 months and then anonymized, email logs purged after 90 days, Stripe handling card data, Google sign-in for admins, and the
cookies and tracking described in the cookie section (analytics and marketing only after consent). The final legal wording is the owner's responsibility.
Responsive design (desktop, landscape phone, portrait phone)
Everything in this spec must work in three views: desktop, a phone held horizontally (landscape) and a phone held vertically (portrait). The three views use the same breakpoints as the cookie panel.
Desktop	Width 1024 px or<br>more (tested at<br>1280 x 800)	Full layout: multi-column product grids, horizontal<br>header with the menu, cookie panel horizontal, admin<br>side menu always visible,tables with everycolumn.
Phone,<br>landscape	Wider than 640 px<br>and no taller than<br>500 px (tested at<br>812 x 375)	Short screens: compact header and banners, product<br>grid of 2 to 3 columns, checkout in two columns,<br>modals scroll inside themselves, cookie panel<br>horizontal and low, admin side menu collapsed<br>behind a menu button.
Phone,<br>portrait	Up to 640 px wide<br>(tested at 390 x<br>844)	One column: hamburger menu, single-column<br>product cards, stacked form fields, sticky Add to Cart<br>and checkout buttons, cookie panel vertical, modals<br>as full-screen sheets, admin tables turn into stacked<br>cards.

Every page and every admin screen works in all three views: public pages, cart, checkout, order lookup, banners, cookie panel, legal pages and the whole /AdminCAS area (login, dashboard, orders, inventory, promotions, banners, users, permissions, settings, audit).
Mobile-first Tailwind: base styles are for the portrait phone, then sm (640 px) and lg (1024 px) breakpoints add the larger layouts. Landscape phones are handled with a media query on orientation and a maximum height of 500 px, so a rotated phone is not treated as a desktop.
No horizontal scrolling at any width from 320 px up, except inside data tables, which scroll inside their own container or become stacked cards on a portrait phone. Text stays readable without zooming and layout never relies on hover.
Touch: buttons, toggles, quantity controls and links are at least 44 px; the product card quantity box and the Pause button stay easy to tap. Safe-area insets keep content clear of notches and home bars.
Rotation: the layout follows the device when it is rotated; the cart, checkout form values and open dialogs keep their state, and the moving banners and the cookie panel switch layout without a reload.
The admin toggle tables, order detail and product cards remain usable on a phone: switches are large, greyed-out read-only switches stay visible, and long forms scroll with a sticky Save and Cancel bar.
Images use responsive sizes (Cloudinary transformations by width) so phones do not download desktop-size pictures. Stripe Elements adapt to the screen width.
Tests: Playwright runs the main flows at 1280 x 800, 812 x 375 and 390 x 844: browse and add to cart, checkout, order lookup, banners and cookie panel on the public site; sign in, orders, inventory and users in the admin. The tests fail on horizontal page scrolling, controls smaller than 44 px and overlapping fixed elements.
12. Backend structure, security and environment
Backend folder structure
src/server.js, app.js	Server start, Express app and routes
config/	Env loader, db pool, stripe, mailer, cloudinary
db/migrations,<br>db/seeds	Numbered SQL migrations, seed script (first admin, demo data)
routes/, controllers/	Routing; thin controllers without business logic or SQL
services/	Pricing, stock, slots, orders, payments, refunds, promotions,<br>giftCards,emailService,reports
repositories/	All SQL queries
middleware/	auth, requireRole, validate, rateLimit, errorHandler
validators/	Zod schemas
jobs/	expireOrders, retryEmails
emails/templates/	English templates
utils/	money (cents), dates, errors, logger
tests/	Unit and integration tests

Rules
Layers: routes, controllers, services, repositories. Only repositories touch the database.
One pure pricing function used by both quote and checkout start.
pg connection pool to Neon with SSL; every multi-step write uses a transaction.
Custom AppError and one errorHandler; raw database or Stripe errors never reach the client.
Admin authentication is Google Sign-In only; no passwords are stored or accepted anywhere. Server-side sessions (see Session and infrastructure security); two roles (admin, supervisor) plus a permission check on every route (requirePermission); rate limit on POST /auth/google.
Google Sign-In (admins only): the frontend gets a Google ID token and sends it to POST /auth/google. The backend verifies it with Google (signature, audience equals GOOGLE_CLIENT_ID, not expired, email_verified true), then looks up an active admin by email. If none exists the request is rejected with a generic error; accounts are never auto-created. On the first sign-in it stores google_sub; later sign-ins must match both the email and the stored google_sub. On success it creates a serverside session.
Rate limits on login, checkout, promotion code, gift card, order lookup and ZIP check.
Zod validation on every body, query and parameter; parameterized SQL; Helmet with the headers in Session and infrastructure security; CORS limited to FRONTEND_URL (normally unused because the frontend and API share one origin).
Webhook route registered before express.json() with raw body.
Order lookup returns generic errors. Logs contain no secrets or card data.
ES modules, async/await, ESLint and Prettier, one task per commit (feat(orders): ...).
Environment keys
backend/.env	PORT, NODE_ENV, DATABASE_URL<br>(application role),<br>DATABASE_MIGRATION_URL (migration<br>role), FRONTEND_URL, TRUST_PROXY,<br>PROXY_SHARED_SECRET,<br>PROXY_SHARED_SECRET_PREVIOUS<br>(rotation only), MAX_ACTIVE_ADMINS<br>(default 10), SESSION_COOKIE_NAME,<br>SESSION_MAX_AGE_HOURS,<br>SESSION_IDLE_MINUTES	DATABASE_URL needs a<br>Neon project
backend/.env	STRIPE_SECRET_KEY,<br>STRIPE_WEBHOOK_SECRET	Stripe test keys
backend/.env	AI_PROVIDER, AI_API_KEY, AI_MODEL,<br>AI_DAILY_LIMIT(default 30)	Optional. The SEO AI<br>feature stays disabled


		while AI_API_KEY is empty
backend/.env	SMTP_HOST, SMTP_PORT, SMTP_USER,<br>SMTP_PASS, EMAIL_FROM,<br>ADMIN_NOTIFY_EMAIL, EMAIL_MODE,<br>EMAIL_TEST_ALLOWLIST	Mailbox app password
backend/.env	CLOUDINARY_CLOUD_NAME,<br>CLOUDINARY_API_KEY,<br>CLOUDINARY_API_SECRET	Required: product,<br>category, home page and<br>About Us pictures
backend/.env	GOOGLE_CLIENT_ID	Google OAuth client ID<br>(Google Cloud Console);<br>same value as the<br>frontend key
backend/.env	SEED_ADMIN_EMAIL	Used once by the seed<br>script
frontend/.env	REACT_APP_API_URL (relative /api/v1),<br>REACT_APP_STRIPE_PUBLISHABLE_KEY,<br>REACT_APP_GOOGLE_CLIENT_ID,<br>REACT_APP_GA_MEASUREMENT_ID<br>(optional), REACT_APP_META_PIXEL_ID<br>(optional)	Public values only;<br>embedded in the bundle
Cloudflare<br>Pages<br>(Function)	BACKEND_URL, PROXY_SHARED_SECRET	Pages environment<br>variable and secret, never<br>in the frontend bundle.<br>PROXY_SHARED_SECRET<br>is also added to<br>backend/.env.

Each folder also has a .env.example with empty values. Real .env files are in .gitignore.
Session and infrastructure security
The admin dashboard uses server-side sessions. There is no JWT and no token in localStorage or sessionStorage. Only the cart and the cookie choice (cas_cookie_preferences) use localStorage.
Session ID generation and lifecycle
Session ID: 128 random bits from a cryptographically secure source, for example crypto.randomBytes(16).toString("hex"). Never use Math.random, timestamps, counters or admin IDs.
Storage: the raw ID exists only in the cookie. The database stores its SHA-256 hash in admin_sessions, so a database leak does not expose usable session IDs.
A new session ID is created at every successful Google sign-in. Any previous ID is discarded, which prevents session fixation. Sessions are created only after full authentication, never for anonymous visitors.
Lifetime: idle timeout SESSION_IDLE_MINUTES (default 30) and absolute maximum SESSION_MAX_AGE_HOURS (default 8). The server checks both on every request and deletes expired sessions.
Logout: POST /auth/logout deletes the database row and clears the cookie. Deactivating an admin deletes all of that admin sessions immediately.
Unknown, expired or malformed session IDs return 401 with a generic error and no detail.
Session cookie
Attributes: HttpOnly (JavaScript cannot read it), Secure (sent only over HTTPS), SameSite=Lax, Path=/, no Domain attribute, and a Max-Age matching the session.
Name: __Host-cas_sid in production (the __Host- prefix forces Secure, Path=/ and no Domain). SESSION_COOKIE_NAME is configurable. In local development over http the Secure flag and the prefix are off.
The frontend never sees the session ID. API calls use credentials: "same-origin" (or include) and the browser attaches the cookie.
SameSite=Lax needs the frontend and the API to be the same site. Serve the API under the frontend origin (see Deployment) so the cookie is sent and CORS with credentials is not needed.
CSRF protection
SameSite=Lax blocks most cross-site requests but is not enough alone. Every POST, PATCH and DELETE under /api/v1/admin must also send the X-CSRF-Token header, whose value is stored in the session and returned by GET /auth/me.
The server also checks that the Origin (or Referer) header equals FRONTEND_URL on those requests, and only accepts application/json bodies.
GET requests never change data.
Transport security (HTTPS everywhere)
All routes are served over HTTPS only, in production. Render terminates TLS in front of Express, so the app sets trust proxy (TRUST_PROXY=1) and redirects any request whose X-Forwarded-Proto is http to the https URL with a 301. Health checks may be exempt.
Cookies marked Secure are never sent over http. The webhook endpoint is HTTPS only as well.
Local development over http://localhost is the only exception.
HTTP security headers (Helmet)
Helmet is enabled on every API response and configured explicitly, not left to defaults.
Strict-Transport-Security: max-age=31536000; includeSubDomains. Add preload only after the final domain is stable.
Content-Security-Policy: default-src 'self'; script-src 'self' https://accounts.google.com/gsi/client; frame-src https://accounts.google.com/gsi/; connect-src 'self' https://accounts.google.com/gsi/; style-src 'self' https://accounts.google.com/gsi/style; img-src 'self' data: plus the image hosts in use (for example https://res.cloudinary.com); object-src 'none'; base-uri 'self'; formaction 'self'; frame-ancestors 'none'. No unsafe-inline or unsafe-eval for scripts. Start in report-only mode while building, then enforce. Verify the Google domains against the current Google Identity Services documentation. The analytics and marketing hosts (googletagmanager.com, google-analytics.com, connect.facebook.net, facebook.com) are added to script-src, connect-src and img-src only when their IDs are configured. A CSP cannot depend on consent, so the consent gate in section 16 is what keeps them from loading. For the embedded payment form, script-src also allows https://js.stripe.com, frame-src allows https://js.stripe.com and https://hooks.stripe.com, and connect-src allows https://api.stripe.com (verify against the current Stripe documentation); these Stripe hosts are needed for checkout and are not trackers.
X-Frame-Options: DENY (with frame-ancestors 'none'), so the site and the admin dashboard cannot be framed.
Also enabled: X-Content-Type-Options: nosniff, Referrer-Policy: strict-origin-whencross-origin, Cross-Origin-Opener-Policy (same-origin-allow-popups so the Google sign-in popup keeps working), and removal of the X-Powered-By header.
Responses with admin or order data send Cache-Control: no-store.
The frontend HTML is served by Cloudflare Pages, not by Express, so the same headers must be set in frontend/public/_headers. A test checks headers on both the API and the frontend.
Session and infrastructure tests
Session ID is 32 hex characters, unique across many generated values, and different after each login.
The cookie has HttpOnly, Secure, SameSite=Lax and the correct lifetime; it is cleared at logout.
Idle timeout, maximum age, deactivated admin and tampered ID all return 401.
POST, PATCH and DELETE without a valid CSRF token or Origin are rejected with 403.
A plain http request is redirected to https; HSTS, CSP, X-Frame-Options and the other headers are present.
Order numbers are unique and not sequential; lookup limits return 429 after the allowed attempts; mismatches return identical generic responses.
Google tokens with a wrong issuer, wrong audience, expired time, unverified email, reused nonce or unknown admin email are rejected.
Oversized bodies return 413, and list endpoints enforce the page and date-range limits.
Refunds return 403 REAUTH_REQUIRED when the last sign-in is older than 15 minutes; every admin change creates an audit row.
The webhook rejects missing or invalid signatures and livemode mismatches; the application database role cannot change the schema or edit audit rows.
Through the proxy: the session cookie is set and sent, /api calls without X-ProxySecret are rejected, a spoofed X-Client-IP is ignored, and rate limits use the real visitor IP.
Customer text containing script tags, quotes and line breaks is escaped in emails and shown inertly in admin screens and the email preview; CSV cells starting with =, +, - or @ are neutralized.
A Google token older than 5 minutes is rejected; GET /auth/nonce is rate limited and expired nonces are removed.
The proxy secret check is timing-safe, rejects missing and wrong values, and accepts the previous secret during rotation.
Sort and filter parameters outside the allow-list return 400; a post-login return path pointing outside /AdminCAS is ignored.
Admin management: the primary owner can list, add, modify and deactivate admins and supervisors; an admin with the delegated users.manage toggle can do so for supervisors only; other admins can read the list (GET succeeds, writes return 403) and supervisors get 403 on all of it; the list shows email, name, role, status and last sign-in; duplicate or invalid emails are rejected; a newly added email can sign in
with Google and an unlisted email cannot; changes need a recent sign-in; each change creates an audit row and a notification.
Permissions: the primary owner and admins with permissions.manage can edit supervisor toggles; other admins can read them but PUT returns 403 and the UI shows greyed-out switches; only the primary owner can grant or remove users.manage and permissions.manage (403 PRIMARY_OWNER_ONLY otherwise); a supervisor can use only the switched-on actions and gets 403 on the rest; a toggle change applies on the next request; locked permissions cannot be switched on; each change is audited.
Primary owner: no admin can deactivate, demote, restrict or change the permissions of the primary owner (403 PRIMARY_OWNER_PROTECTED, audited); only one primary owner exists; each profile creation, modification, deactivation, reactivation, role or permission change, and each blocked attempt, sends an alert email to the primary owner with who, what, old and new value, time and IP; a failed alert email does not block the change.
Terms: /terms is public and shows the latest version; PUT /terms and restore return 403 without terms.edit and succeed with it; switching the toggle changes access on the next request; content over 50 KB is rejected; script tags and raw HTML in Markdown are not rendered; every publish creates a new version, an audit row and an alert email; orders store the terms_version_id.
Privacy: /privacy is public and shows the latest version; PUT /privacy and restore return 403 without privacy.edit and succeed with it; terms.edit does not grant privacy.edit and the reverse; content over 50 KB is rejected; raw HTML in Markdown is not rendered; every publish creates a new version, an audit row and an alert email; orders store the privacy_version_id.
SEO: seo.edit and seo.generate are separate toggles and return 403 without them; titles over 60 or descriptions over 155 characters are rejected; slugs are unique kebab-case; generation output that is not valid JSON or fails the schema returns 500 AI_GENERATION_FAILED and changes nothing; the rate and daily limits return 429; raw HTML and script in AI text are not rendered; JSON-LD cannot be broken by text containing script tags; canonical uses FRONTEND_URL; admin and checkout pages are noindex.
Cookie consent: before any choice there are no Google Analytics or Meta Pixel script tags, requests or cookies (checked in the DOM and with Playwright network logs); Accept All and Reject Non-Essential render with identical classes and size; Analytics and Marketing start OFF and Strictly Necessary is locked ON; saving writes cas_cookie_preferences with expiresAt 12 months later; an expired, malformed or older-version record is cleared and the banner returns; withdrawing a category
removes its cookies and stops the script; the GPC signal keeps Marketing OFF; the floating button reopens the modal; the modal traps focus and closes with Escape; the modal shows three categories, Strictly Necessary is ON with a disabled toggle, Analytics and Marketing start OFF and can be toggled individually, and Save Preferences writes localStorage and closes the modal; trackers never load on /AdminCAS, /checkout and /order pages; the banner is docked at the bottom right, horizontal above 640 px or in landscape and stacked vertically on a portrait phone (checked at 1280, 812 landscape and 390 portrait widths); the Collapse button shrinks it to the bottom-right button without saving a choice and aria-expanded reflects the state; Escape collapses it; after a choice it collapses by itself; the collapsed button never overlaps the cart or checkout actions.
Additional security requirements
These requirements come from the security review and apply on top of the session and header rules above.
Guest order lookup and order numbers
Order numbers are not guessable: format CAS-YYMMDD- followed by at least 8 random characters from an unambiguous alphabet (no 0, O, 1, I, L), generated with a cryptographically secure source. They are never sequential.
POST /orders/lookup and POST /orders/cancel need order number plus email. Limits: 5 attempts per IP per 15 minutes and 10 failed attempts per order number per hour, then 429. Counters are stored in the database.
A mismatch always returns the same generic 404 with the same response shape and similar timing, so it never reveals whether an order or email exists.
The response returns the minimum: items, amounts, status, slot and the city and ZIP of the delivery address. It never returns the full street address, phone number or internal IDs.
Google ID token verification
Verify the token on the server with Google's official library (google-auth-library verifyIdToken). Never trust a token decoded only in the browser.
Required checks: valid signature, issuer is accounts.google.com or https://accounts.google.com, audience equals GOOGLE_CLIENT_ID, not expired, email_verified is true, sub is present.
Replay protection: GET /auth/nonce returns a random one-time nonce (stored as a hash in auth_nonces, valid 5 minutes). The frontend passes it to Google, and
POST /auth/google accepts the token only if its nonce claim matches an unused, unexpired nonce. The nonce is then marked used.
If the redirect mode of Google Sign-In is ever used, also compare the g_csrf_token cookie and body value.
POST /auth/google also requires the Origin check. Failed attempts count toward the lockout below.
Request size and abuse limits
JSON body limit 100 KB (the Stripe webhook accepts up to 256 KB raw). Larger requests get 413.
Cart limits: at most 50 lines and quantity 1 to 99 per line. Text fields have maximum lengths in the Zod schemas, and unknown fields are rejected.
Admin lists and reports are paginated: default 25, maximum 100 per page. Report date ranges are limited to 366 days.
Server timeouts: request timeout 15 seconds and headers timeout set explicitly, so slow clients cannot hold connections.
CSV export streams the data and is limited to the requested range.
Rate limiting and lockout storage
Lockout for failed admin sign-ins is stored in login_attempts (database), so it survives restarts and spin-downs: 5 failures per IP in 15 minutes locks that IP for 15 minutes. The response stays generic.
Other rate limits (checkout, promotion code, ZIP check; gift card code attempts use the database counters) may use an in-memory limiter, accepting that counters reset on restart; the demo runs a single instance.
The visitor IP comes from the X-Client-IP header only when X-Proxy-Secret matches PROXY_SHARED_SECRET (and trust proxy is configured); the app never trusts clientsupplied forwarded headers.
Admin audit log and sensitive actions
admin_audit_log is append-only: admin_user_id, action, entity_type, entity_id, old_value and new_value (JSON, no secrets), ip, user_agent, created_at. The application database role can insert and read it but not update or delete rows.
Logged actions: sign-in success and failure, logout, admin created or deactivated, changes to taxes, zones, discounts, promotions, gift cards, banners, slots and settings, stock changes, order status changes, cancellations and refunds. Changes to email templates are logged too. Changes to the About Us pictures and text are logged too.
Admins can read the log at GET /api/v1/admin/audit-log and /AdminCAS/audit.
Sensitive actions (refunds, cancelling a paid order, creating or deactivating admins) require a recent sign-in: the session stores recent_auth_at, and the server answers 403 REAUTH_REQUIRED if it is older than 15 minutes. The frontend then asks the admin to sign in with Google again.
A "sign out everywhere" action deletes all sessions of that admin.
Stripe redirects and webhook
The return_url for payment confirmation is built on the server from FRONTEND_URL and the order number. It never comes from client input, which prevents open redirects.
The webhook route is mounted before express.json, sessions, CSRF checks, CORS and the normal rate limiter. It verifies the signature with the raw body (stripe.webhooks.constructEvent, default 5-minute tolerance) before parsing anything, and rejects a missing or invalid signature with 400.
The webhook also checks that the event livemode matches the environment, and it processes each event ID once (stripe_events).
STRIPE_WEBHOOK_SECRET can be rotated without downtime by accepting the old and new secret briefly.
Database access
Two database roles: the application role (DATABASE_URL) has only SELECT, INSERT, UPDATE and DELETE on application tables and cannot change the schema; the migration role (DATABASE_MIGRATION_URL) is used only by the migration script.
admin_audit_log gives the application role INSERT and SELECT only.
SSL is required on every connection, and connection strings are never logged.
Uploads, dependencies and personal data
Uploads (Cloudinary): admin only, CSRF required, the real file type is checked from the file content (JPG, PNG or WebP), SVG is rejected, maximum 5 MB, and the server generates the stored file name.
Commit package-lock.json, install with npm ci in builds, run npm audit, and enable Dependabot alerts.
Customer personal data (name, phone, address, email) is anonymized 24 months after the order, and email_log bodies are purged after 90 days. The public demo uses fake customer data only.
Extra headers: Permissions-Policy: camera=(), microphone=(), geolocation=() and Cross-Origin-Resource-Policy: same-origin.
Security hardening (second review)
These items close the gaps found in the second security review. They apply on top of all earlier security rules.
Customer text, emails and script injection
All customer-supplied text (name, phone, address, notes, promotion code, gift card code) is treated as untrusted everywhere: in emails, admin screens, reports, CSV exports and logs.
Email templates escape every inserted value for HTML; header values (subject, recipient, reply-to) reject line breaks to prevent header injection.
The admin email preview shows the stored email in a sandboxed iframe (sandbox attribute with no permissions, srcdoc) or as sanitized text, never as page HTML. email_log.body_html is never injected into the admin page directly.
The React code never uses dangerouslySetInnerHTML or innerHTML with stored or customer data. If rich text is ever needed, it goes through a sanitizer with an allowlist.
CSV exports prefix cells that start with =, +, - or @ with an apostrophe so spreadsheet formulas cannot run.
Google token freshness and nonce endpoint
POST /auth/google rejects an ID token whose issue time (iat) is more than 5 minutes old, in addition to the expiry check. For the re-authentication step before sensitive actions, the token must have been issued after the request for that action started (it carries a fresh nonce).
GET /auth/nonce is rate limited (for example 10 per IP per minute through login_attempts), and the cleanup job deletes expired and used nonces every few minutes. The table also has a maximum row count, so a flood cannot grow it without limit.
Proxy secret handling
PROXY_SHARED_SECRET is at least 32 random characters, generated with a secure source, and different in each environment.
The backend compares it with crypto.timingSafeEqual (after checking equal length) and never logs it.
Rotation: the backend accepts a current and a previous secret at the same time (PROXY_SHARED_SECRET and PROXY_SHARED_SECRET_PREVIOUS). Update Cloudflare first, then remove the previous value on Render.
Safe queries, sorting and redirects
Admin list endpoints accept sort and filter fields only from a fixed allow-list per endpoint. Sort direction is limited to asc or desc. Field names from the request are never placed into SQL text; values always use parameters.
If the login page remembers where to return after sign-in, the value must be a relative path that starts with a single slash and stays inside /AdminCAS. Anything else (full URLs, //host, backslashes) is replaced by the dashboard route.
Stripe redirect URLs and any other redirect are built on the server (already required) and never use request input.
CSP and inline styles
The CSP does not allow unsafe-inline for scripts. React style props produce inline style attributes, which style-src blocks. The frontend uses Tailwind classes and CSS files instead of inline styles.
If a library needs inline style attributes, allow them only through style-src-attr and document the exception; style elements stay blocked.
Known and accepted risks
A person who fails order lookups on purpose can use up the failed-attempt count for another order number and temporarily block that lookup. Accepted for the demo; the About Us page remains available.
The Google sign-in script is loaded from Google and cannot use subresource integrity. Accepted; the CSP limits it to the Google domains.
Admin management (who can sign in)
The primary owner can add the emails of new admins and supervisors, and can delegate the adding of supervisors to chosen admins. Those people can then sign in with Google. There is no other way to get access.
Who can add: the primary owner, and admins to whom the primary owner delegated users.manage (supervisors only), from /AdminCAS/users, with POST /api/v1/admin/users (email, optional name, role admin or supervisor). Other admins see the list of authorized users read-only; supervisors cannot see it.
Roles: only the primary owner can create, modify or deactivate admins and change a role to or from admin. A delegated admin can manage supervisors only. Nobody can change their own role or permissions, and the primary owner can never be deactivated or demoted.
The email is trimmed, converted to lowercase, validated as an email address, and must not already exist. The person must sign in with a Google account whose verified email matches; unknown emails are still rejected with the generic error.
The new admin does not get a password or an invitation link. The screen tells the adding admin to ask the person to sign in at /AdminCAS/login. If the Google account email differs from the entered email, sign-in fails.
Safety limits: adding, modifying or deactivating a user requires a sign-in from the last 15 minutes (REAUTH_REQUIRED), is rate limited (for example 10 changes per admin per hour), and the total number of active admins and supervisors is capped (default 10, configurable).
Every add, deactivation, reactivation, role change and permission change is written to admin_audit_log with who did it and the person affected, and always sends an email to the primary owner (see Primary owner). ADMIN_NOTIFY_EMAIL is used only for new paid order alerts.
Deactivating a supervisor or admin deletes all their sessions immediately. Users are never deleted from the database; "delete" in the screens means deactivate.
Accepted risk: a delegated admin could add or disable supervisors, and the primary owner account is the main point of control, so protect it with two-step verification and delegate sparingly. Delegates cannot add admins, delegate further or touch the primary owner. The limits above (fresh sign-in, rate limit, cap, audit log, notification email, Google verified email) reduce the risk further. If the owner loses the account, recovery is the database procedure below.
Roles and permission toggles
There are two roles: admin and supervisor. Admins have full access. Each supervisor has a set of on/off permissions, shown in a toggle table that the primary owner (and admins it delegates to) can edit; other admins see it read-only with greyed-out switches.
Primary owner: authorizes access, manages users and permissions, and is the only one who can delegate that task. Admin: full operational access to every other area; read-only view of users and permissions unless the owner delegated users.manage or permissions.manage. Supervisor: day-to-day work only, never sees or manages users, profiles or access.
Permissions are checked by the server on every request from the database, not from the session, so a toggle change applies on the next request. The UI only hides what the server would reject anyway.
No privilege escalation: nobody can edit their own toggles, and a supervisor can never receive a locked permission.
Delegation: users.manage and permissions.manage are off for every admin by default and can be switched on per admin only by the primary owner. They can never be switched on for a supervisor, and audit.view stays locked for supervisors. Delegates cannot pass delegation on.
Changing toggles needs a sign-in from the last 15 minutes, writes admin_audit_log (person, permission, old and new value) and is rate limited with the other user changes.
New supervisors start with the supervisor defaults below. A deactivated person loses access and all sessions at once.
orders.view	See the orders list and the<br>daily view; available to every<br>role	On	On (locked on)
orders.update_statu<br>s	Move orders through the<br>status flow	On	On
orders.cancel_refund	Cancel paid orders and<br>refund	On	Off
reports.view	See the daily summary and<br>sales report	On	On
reports.export	Export CSV	On	Off
inventory.manage	Categories, products,<br>pictures and stock	On	Off<br>f
pricing.manage	Delivery zones	On	Off
taxes.manage	Taxes: create, edit, scope and<br>deactivate	On	Off
emails.manage	Email handling: edit, preview,<br>switch on or off the status<br>email templates and resend<br>order emails	On	Off (can be<br>switched on per<br>supervisor)<br>f
aboutus.manage	Manage the About Us page:<br>pictures and the text card	On	Off (can be<br>switched on per<br>supervisor)
promotions.manage	Promotion codes, automatic<br>discounts andgift cards	On	Off
banners.manage	Create, schedule and delete<br>homepage banners	On	Off


welcome.manage	Edit the welcome banner on<br>the home page	On	Off (can be<br>switched on per<br>supervisor)<br>f
photos.manage	Add, reorder and remove the<br>home page photos (up to 5)	On	Off (can be<br>switched on per<br>supervisor)
slots.manage	Create, edit, close and delete<br>delivery and pickup slots in<br>the calendar, weekly patterns<br>and closures	On	Off (can be<br>switched on per<br>supervisor)<br>f
settings.manage	Store settings	On	Off
terms.edit	Edit and publish the Terms<br>and Conditions	On	Off (can be<br>switched on per<br>supervisor)
privacy.edit	Edit and publish the Privacy<br>Policy	On	Off (can be<br>switched on per<br>supervisor)<br>f
seo.edit	Edit SEO fields (meta title,<br>description, slug)	On	Off (can be<br>switched on per<br>supervisor)<br>f
seo.generate	Use the AI auto-complete<br>(costs quota)	On	Off (can be<br>switched on per<br>supervisor)
users.manage	Add, modify and deactivate<br>supervisors (delegated); the<br>list is read-only for other<br>admins	Off (primary<br>owner can<br>delegate)	Locked off
permissions.manage	Edit the supervisor toggle<br>table (delegated); read-only<br>for other admins	Off (primary<br>owner can<br>delegate)	Locked off
audit.view	Read the audit log	On	Locked off

Primary owner
The primary owner is the first admin, created by the seed script. It is not a third role: it is an admin with extra protection and extra alerts.
Protected: nobody, including other admins and delegates, can restrict, demote, deactivate, delete or change the permissions of the primary owner. The server rejects such requests with 403 PRIMARY_OWNER_PROTECTED and records the
attempt in admin_audit_log. The toggle table shows the primary owner as locked. Only the primary owner can delegate access management.
Always has full access: the primary owner is an admin whose access is never limited by toggles, and its sessions are never ended by another admin.
Alerts: the primary owner always gets an email for any change to a profile: profile created, modified, deactivated or reactivated, role changed, permission toggled, and any blocked attempt to change the primary owner. The email says who did it, which profile, what changed (old and new value), when, and from which IP. The email goes to the primary owner Google email stored in admin_users.
Delivery: alert emails are stored in email_log (order_id empty) and sent in every EMAIL_MODE, because the primary owner email is always on the allow-list; the unsent preview behavior does not apply. A failed alert is retried and never blocks or rolls back the change, but it is flagged in the audit log.
Alert content is escaped like other emails and contains no secrets. The same event is also visible in the audit log.
Changing the primary owner (for example when the owner loses the Google account) is done only by the seed or recovery procedure directly in the database, never through the app. Keep this procedure documented in the README.
Primary owner sign-in follows the same Google rules as every admin; there is no password and no bypass.
First admin setup (admin email placeholder)
The first admin, who becomes the primary owner, is created once by the seed script from SEED_ADMIN_EMAIL in backend/.env. The value in the spec and in .env.example is a placeholder that must be replaced with a real Google account before running the seed.
In backend/.env.example, set: SEED_ADMIN_EMAIL=admin-googleemail@example.com (placeholder, TBD).
Copy .env.example to backend/.env and replace the placeholder with the Google account used to sign in, for example youraddress@gmail.com. No quotes, no spaces around the equals sign, stored in lowercase.
On Render, add SEED_ADMIN_EMAIL under the backend service Environment settings instead of a .env file.
The seed script creates the first admin only if no admin exists, so running it again changes nothing. The script must fail with a clear message if SEED_ADMIN_EMAIL is empty or still equals the placeholder.
Recovery: there is no password fallback. If the only admin loses access to the Google account, update the admin row in admin_users directly in the database (set the new email and clear google_sub). Keep a second admin account as a backup.
First Google sign-in: the backend matches the verified Google email to the admin row and saves google_sub. The primary owner can then add other admins and supervisors at /AdminCAS/users by their Google emails, and can delegate supervisor management to chosen admins (see Admin management).
Google OAuth client setup (admin Google Sign-In)
The admin Google Sign-In needs one OAuth client ID of type Web application, created in Google Cloud Console. Menu names in the console change over time, so follow the intent of each step.
Sign in to Google Cloud Console with the Google account that will own the project and create a new project, for example CAS Bakery.
Configure the OAuth consent screen (branding and audience): app name CAS Bakery, a support email, user type External. While the app is in testing mode, add every admin and supervisor Google email as test users; only test users can sign in until the app is published.
Create credentials: OAuth client ID, application type Web application, name CAS Bakery Web.
Under Authorized JavaScript origins, add the local frontend origin (for example http://localhost:5173, the default Vite port) and the deployed frontend origin (the Cloudflare Pages address, for example https://cas-bakery.pages.dev, placeholder TBD). Origins have no path and no trailing slash.
No redirect URI is needed because the frontend uses the Google button and sends the returned ID token to POST /auth/google. Add redirect URIs only if the flow changes to an authorization-code flow.
Copy the Client ID. Put the same value in backend/.env as GOOGLE_CLIENT_ID and in frontend/.env as REACT_APP_GOOGLE_CLIENT_ID. The client secret is not used by this flow and must not be stored in the repository.
Every new frontend URL (for example a custom domain later) must be added to the Authorized JavaScript origins, or Google rejects the sign-in.
Test: sign in with the admin email from SEED_ADMIN_EMAIL, then with a Google account that is not registered and confirm it is rejected.
13. Testing, acceptance criteria and roadmap
Testing plan
Unit	Pricing, tax rounding and allocation, discount selection,	Vitest


(backend)	promotion code and gift card rules, ZIP matching, free-<br>delivery threshold, booking window, cancellation cutoff,<br>refund amounts,status transitionsper fulfillment type	
Integration<br>(backend)	Checkout start with reservations and rollback, webhook<br>handling (paid, expired, refunded, duplicates), concurrent<br>orders for the last item or slot, admin authorization, order<br>lookup privacy ; double-click and repeated start with the<br>same attempt key create one order and one<br>PaymentIntent, hold expiry releases stock and slot, failed<br>and 3D Secure payments keep the hold until it expires,<br>webhook confirms payment_intent.succeeded ; each<br>status change sends one email once, Pickup emails never<br>contain the customer address, templates require the<br>customer name, emails.manage returns 403 without the<br>toggle ; about_photos replace and delete remove the old<br>Cloudinary asset only after the new one is saved,<br>aboutus.manage returns 403 without the toggle	Vitest,<br>Supertest,<br>Neon test<br>branch
Frontend	Cart, checkout validation, slot picker limits, server-<br>provided prices ; cart badge count, Cancel confirmation,<br>countdown display, Pay disabled until valid, Processing<br>state	Vitest, React<br>Testing<br>Library
End to end<br>(optional)	Guest order with Stripe test card, cancellation and refund,<br>admin status flow	Playwright,<br>Stripe CLI
Manual	Apple Pay and Google Pay, emails, mobile layout	Checklist

Acceptance criteria (definition of done)
A guest can order, choose pickup or delivery, pay with Stripe and see the confirmation without owner action.
The amount due shown equals the Stripe charge, and Stripe receives exactly amount_due_cents in one PaymentIntent; the itemized breakdown is shown by our own pages and emails.
An order becomes paid only through the verified webhook; a repeated webhook changes nothing.
Stock and slot capacity never go negative, even with simultaneous orders.
Unpaid orders become expired after 30 minutes and release stock and slot.
Invalid ZIP codes, dates outside the window, closed or full slots, and invalid, inactive or second promotion codes and unusable gift cards are rejected with clear English messages.
Client cancellation works only before the cutoff and refunds follow the stated rules.
Status flows are enforced separately for pickup and delivery and every change is recorded.
The admin manages products, stock, taxes, zones, promotion codes, automatic discounts, gift cards, slots, settings and orders, and sees the daily report by status.
10.No secrets appear in the frontend bundle, logs or repository.
11.The UI is in English and works in three views: desktop, landscape phone and portrait phone.
12.Only pre-registered, active admins can enter the dashboard with Google; unknown or deactivated Google accounts are rejected.
13.Admin sessions use a 128-bit random ID in an HttpOnly, Secure, SameSite=Lax cookie; all traffic is HTTPS; the required security headers are present on API and frontend responses.
14.A session is renewed at login, ends at logout, idle timeout or maximum age, and an expired or unknown session ID is rejected.
15.Order numbers are unguessable, order lookup is rate limited and returns minimal data with a generic error on mismatch.
16.Google sign-in verifies issuer, audience, expiry, verified email and a one-time nonce, and failed attempts trigger a database-backed lockout.
17.Admin changes, sign-ins and refunds appear in the append-only audit log, and sensitive actions need a sign-in from the last 15 minutes.
18.Customer-supplied text cannot run script in emails, the email preview, admin screens or CSV exports.
19.Google sign-in tokens must be recent (5 minutes) and the nonce endpoint is protected against flooding.
20.The primary owner can add, modify and deactivate admins and supervisors by Google email and can delegate supervisor management to chosen admins; other admins see the list of authorized users read-only; supervisors cannot see it; changes are limited, audited and notified.
21.The primary owner (or an admin with permissions.manage) controls each supervisor's access with the toggle table; other admins see it read-only with greyedout switches; a supervisor can do only what is switched on, and the server enforces it on every request.
22.The primary owner can never be restricted, deactivated or deleted, is the only one who can delegate user and permission management, and always receives an email for every profile and permission change.
23.Every page has a header with the logo, a body and a footer with a Terms and Conditions link; the admin edits the Terms and they are saved in Neon with version
history; only admins and supervisors with the terms.edit toggle can edit them. The footer also shows an editable signature (default CAS Bakery 2027) that an admin can change in the settings.
24.The footer of every page also links to a Privacy Policy that admins edit, saved in Neon with version history; only admins and supervisors with the separate privacy.edit toggle can edit it.
25.Public pages have editable title, description, canonical and structured data; the optional AI auto-complete only suggests text that an admin with the toggle reviews and saves, and the app works fully without it.
26.A cookie banner with equal-weight Accept All, Reject Non-Essential and Customize Preferences buttons appears until the visitor chooses; analytics and marketing scripts load only after explicit consent, the choice is stored in cas_cookie_preferences for 12 months, and a persistent Manage Cookie Preferences link lets the visitor change it at any time. The banner is collapsible and docked at the bottom right: horizontal on desktop and landscape screens, vertical on a portrait phone, and collapsed it becomes a small bottom-right button.
27.With the inventory.manage toggle, an admin can set the picture of the See all Products card (parent of all categories, shown on the home and menu pages and opening the whole catalogue), create categories inside it and add products to them with a single Cloudinary picture, publish them separately, and manage stock per day, week, month or open; the public sees only published products of published categories, Only N available below 10, and Out of stock at 0, and a low-stock email is sent once per crossing.
28.With the promotions.manage toggle, an admin can create promotion codes (percentage or fixed, valid from and until a date and time, for all products, categories or products, with the status set up, active or expired) and gift cards with a unique code and a validity in months or years; a customer can use one promotion code and one gift card per order, the discount applies before taxes, the gift card pays after taxes and keeps its remaining balance, and a used or expired gift card becomes inactive.
29.With the banners.manage toggle, an admin can create up to 3 banners that are active at the same time, each with an activation and a deactivation date and time and the status set up, active or inactive; active banners show at the top of the home page with the text moving from right to left, can be paused, and stay still for visitors who prefer reduced motion.
30.Every public page and every admin screen works and is tested in three views: desktop (1280 x 800), landscape phone (812 x 375) and portrait phone (390 x 844),
with no horizontal page scrolling, touch targets of at least 44 px and the layout following the device when it is rotated.
31.The home page has a header with the tabs About Us, Orders and Shopping cart, a welcome banner, a photo banner of up to 5 pictures that change every 7 seconds, and the catalogue cards created by the admin; the welcome banner is edited only with the welcome.manage toggle and the photos only with the photos.manage toggle, and both work in desktop, landscape phone and portrait phone views.
32.Pressing a category card on the home page opens the Products page filtered to that category, with the other category cards and See all Products available at the top; on every page except the home page the header tabs are Home, Products, Cart and Orders, and the tab of the current page is clearly different from the others.
33.With the slots.manage toggle, an admin can create, repeat weekly, edit, close, reopen and delete delivery and pickup slots in a calendar and decide how many deliveries or pickups are available in each slot; customers see only the open slots with places left for their chosen fulfillment type at checkout and pick a time; a day with no slot left shows No availability for this day and cannot be booked; a full slot cannot be booked, even by simultaneous orders; a slot with active orders cannot be deleted or have its time changed or its capacity set below the booked count; supervisors without the toggle get 403 and every change is audited.
34.With the taxes.manage toggle, an admin can create a tax with a name and a percentage, and assign it to the whole catalogue, a category or a product, and can mark a product or category as No tax. Prices are shown without taxes. At checkout the breakdown shows one line per tax name with a single summed amount even when the tax applies to several products; a second, different tax appears on a second line; all of them are added to the total. Products outside every scope or marked No tax are not taxed, delivery is never taxed, gift cards are sold manually outside the app and the app adds no tax to their sale, and changing a tax does not alter existing orders. The admin sees a warning on active products that no tax covers and that are not marked No tax. Without the toggle, the taxes screen is hidden and the endpoints return 403.
35.The purchase flow works end to end: the Cart tab shows the item count; after adding, Add More keeps the cart, Cancel asks for confirmation before emptying it, and Pay opens the checkout; quantities can be changed and items removed in the cart; the checkout follows the steps contact, fulfillment, delivery address, payment, review and shows products, taxes, delivery fee and total with an Edit link to the cart and the refund policy checkbox that links to /terms; card payments ask for Name on Card, card number, expiry and CVV in Stripe fields and for a billing address, Apple Pay and Google Pay ask only for the delivery address; Pickup shows a delivery fee of
$0.00; a visible 30-minute countdown ends by releasing the hold; declined cards and failed 3D Secure show clear messages and allow a retry; the Processing state locks the form; pressing Pay twice never creates two orders or two charges; and the confirmation page and email show the full breakdown.
36.With the aboutus.manage toggle, an admin can add any number of pictures to the About Us page (stored in Cloudinary, with alt text), reorder and delete them, replace a picture so that the old one is deleted from Cloudinary only after the new one is saved, and write the text card with a title and text and a preview; the public /aboutus page shows the pictures in order, the text and the store details; without the toggle the section is hidden and the API returns 403.
37.When a customer places an order it appears in the admin dashboard with its details; any role can open the orders list for a chosen date, sorted by slot time, and filter by type and status; changing the status to Received, Preparing, Ready for Pick up, Ready waiting for delivery, On your way or Delivered sends the matching email to the customer automatically and only once per status; every email greets the customer by name; the Received email shows the breakdown, a thank you, and for Delivery the address, date and time, or for Pickup the date, time and the bakery address and never the customer address; with the emails.manage toggle an admin edits each template with a preview and restore default, templates without the customer name are rejected, and without the toggle the section is hidden and the API returns 403.
Implementation roadmap
Each task is built, tested and checked against the spec before the next starts.
0 Setup	1 Folders, .gitignore, .env.example, README. 2 Backend skeleton. 3<br>Frontend skeleton (Vite, Tailwind, router, AppLayout). 4 Neon project and<br>migration runner.
1 Database<br>and admin	5 Migrations for all tables. 6 Admin login with Google Sign-In only<br>(including the Google OAuth client setup in section 12), secure server-side<br>sessions, roles, first-admin seed. 7 CRUD categories, products, stock. 8<br>CRUD taxes (with catalogue, category or product scope) and zones. 9 Slot<br>calendar for delivery and pickup (create, repeat weekly, edit, close,<br>delete), weekly patterns, closures, settings. 34 Terms and Privacy:<br>legal_pages tables, public /terms and /privacy, the editors with preview,<br>versions and restore, footer links and the checkout checkbox (A-12, A-13,<br>section 12), built after tasks 6 and 3. 35 Users and permissions: users list,<br>add, modify and deactivate, the toggle table, delegation, primary owner<br>protection and alert emails(A-9,A-10,A-11,section 12),built after task 6.


	36 Audit log: the append-only log writer used by every admin change and<br>the /AdminCAS/audit screen(section 12),built right after task 6.
	10 Public catalog API and Menu and Product pages. 11 Cart with
2 Storefront	promotion code and gift card inputs. 12 Pricing service with unit tests<br>and /checkout/quote. 13 ZIP check, slot and date endpoints with picker<br>UI.
3 Payments	14 Cart actions, checkout steps and refund policy checkbox. 15<br>/checkout/start with the 30-minute hold, countdown and Stripe<br>PaymentIntent. 16 Embedded Stripe form (cards, Apple Pay, Google Pay),<br>3D Secure, error handling and double-click protection. 17 Webhook,<br>idempotency,successpagepolling,expiry job and lazyrelease.
	18 Order lookup, timeline, client cancellation. 19 Refund service. 20<br>Admin orders, transitions, daily view and report. 21 Email service with
4 Orders<br>and emails	modes, templates, log and retries. 32 Email handling: templates per<br>status, editor with preview, automatic sending on status change, the<br>orders list by date and slot time (section 10 and A-22), built after tasks 20<br>and 21. 33 About Us page: pictures in Cloudinary, text card, admin screen<br>andpublicpage(section 21 and A-23),built after tasks 10 and 28.
	22 Brand styling with the palette in section 11 (fonts and colors set, logo asset cas-bakery-logo), accessibility and responsive checks in the three views (desktop,<br>landscape phone, portrait phone). 23 Security review against the session<br>and additional security requirements in section 12. 24 End-to-end tests<br>and deployment: Render (backend), Cloudflare Pages with the /api proxy<br>Function (frontend), Neon, Stripe test mode. 25 Demo seed script and<br>README. 26 SEO fields, head tags, JSON-LD and sitemap (section 15),<br>then the optional AI auto-complete if a provider is chosen. 27 Cookie
5 Polish and<br>demo	consent banner, preferences modal and consent-gated scripts (section<br>16). 28 Inventory: categories, product cards, Cloudinary pictures, stock<br>periods and the low-stock email (section 17), built right after tasks 7 and<br>10. 29 Gift Cards and promotions: promotion codes, automatic discounts<br>tab, gift cards, checkout fields, gift card holds and redemption (section<br>18), built after tasks 8 and 12. 30 Banners: banners screen, status<br>calculation, the limit of 3 active banners and the moving banner strip on<br>the home page (section 19), built after tasks 10 and 29. 31 Home page:<br>header tabs, welcome banner, photo banner with the 7-second transition,<br>the two toggles and the home content endpoints (section 20), built after<br>tasks 10 and 30.

Deployment (Render backend, Cloudflare Pages frontend, Neon)
Backend	Render Web Service (free),<br>Express	Root backend, build npm install, start node<br>src/server.js, health check /health
Frontend	Cloudflare Pages (free)	Root frontend, build npm run build, output<br>dist, SPA fallback to index.html. A Pages<br>Function in functions/api proxies /api/* to the<br>Render backend. Security headers in<br>public/_headers.
Databas<br>e	Neon (free)	DATABASE_URL with SSL; separate branch<br>for development
Images	Cloudinary for product,<br>category, home page and<br>About Us pictures;<br>public/images for static site<br>images	Cloudinary is required for all admin-<br>uploaded pictures

Free Render web services spin down after 15 minutes of inactivity and take about a minute to wake. The README notes that the first load may take about 1 minute.
Expiry also runs lazily on requests, so the demo stays correct while the scheduler sleeps.
Stripe test mode only. Test card 4242 4242 4242 4242 with any future expiry and CVC (verify in Stripe testing docs). Add the test webhook endpoint or use the Stripe CLI locally.
REACT_APP_ keys must be set in the Cloudflare Pages build settings before the build because Vite embeds them at build time. REACT_APP_API_URL is the relative path /api/v1, so the browser always calls its own origin.
Same-origin API: the frontend (pages.dev address) and the backend (onrender.com address) are different sites, so a SameSite=Lax session cookie would not be sent directly. Cloudflare Pages redirect rules cannot proxy to another domain, so a Pages Function (frontend/functions/api/[[path]].js) forwards every /api/* request to the Render backend and returns the response, including Set-Cookie. The browser then only talks to the frontend origin. Verify this before relying on it, and check the current free-plan request limits for Pages Functions. Locally, the Vite dev server proxies /api to the backend.
HTTPS: Cloudflare Pages and Render both provide HTTPS, and the backend sets trust proxy and redirects plain HTTP. Security headers for static files come from frontend/public/_headers. Pages custom headers may not apply to Function
responses, so the proxy Function sets security headers on its own responses and passes through the headers set by Express. Verify the final headers on both the pages and the /api responses.
 Proxy trust and client IP: the Function adds the header X-Proxy-Secret (value PROXY_SHARED_SECRET, stored as a Cloudflare Pages secret and in backend/.env) and forwards the visitor IP from CF-Connecting-IP as X-Client-IP. Express accepts X- Client-IP only when X-Proxy-Secret matches, and rejects /api requests without a valid secret, so rate limits and lockouts use the real visitor IP and nobody can bypass the proxy by calling the Render URL directly. Cloudflare Pages variables for the Function: BACKEND_URL and PROXY_SHARED_SECRET (not REACT_APP_ keys).
Stripe webhook: Stripe calls the Render backend URL directly (not through Cloudflare). The webhook route is the one /api route that does not require X-ProxySecret and is protected by the Stripe signature instead.
Allowed origins: FRONTEND_URL and the Google authorized JavaScript origin are the Cloudflare Pages address (for example https://cas-bakery.pages.dev, placeholder TBD).
Email: hybrid mode on the deployed demo. Outbound SMTP from Render free is unconfirmed, so previews cover the fallback.
Migrations run before each backend deploy; the first-admin seed runs once manually.
Seed script creates a demo admin, categories, 10 to 15 products with stock, two taxes (one for the whole catalogue, one for a category), two ZIP zones, one automatic discount, one promotion code, one gift card, one banner, a welcome message, two sample home photos, and pickup and delivery slot templates.
README: features, architecture diagram, screenshots, demo admin login at /AdminCAS, test card, cold-start note. Commit .env.example only.
15. SEO and optional AI auto-complete
Goal: help the public pages rank and look good when shared, in English. The manual SEO fields are core. The AI auto-complete is an optional convenience, built last, and the app works fully without it.
SEO fields and page output
Each product, category and main page (home, menu, About Us) can have an SEO entry (table seo_entries): meta title (target 50 to 60 characters), meta description (target 145 to 155), slug and optional body text, in English. Missing values fall back to the product or category name and description.
The SEO panel in the product, category and page forms shows live character counters and a Google-style preview. Slugs are lowercase kebab-case, unique, and old slugs redirect to the new one.
Public pages set their head tags with react-helmet-async: title, meta description, canonical link built from FRONTEND_URL plus the slug (never a hard-coded domain), and Open Graph tags (title, description, image).
JSON-LD structured data is added to the head: Product (name, description, image, offers with price in USD and availability) for product pages, Bakery (name, address, phone, opening hours from settings) for home and About Us, and WebPage elsewhere. It is built from validated fields with JSON.stringify and the characters <, > and & are escaped, so stored text can never close the script tag.
The admin area, cart, checkout and order pages are marked noindex and listed as disallowed in robots.txt. A sitemap.xml lists active products, categories and main pages.
Known limit: the frontend renders in the browser. Google runs JavaScript, but many social link previews do not, so shared links may show generic tags. A later option is to let the Cloudflare Pages Function insert the meta tags for crawlers. This is out of scope for the first version.
The demo runs on a pages.dev address, so canonical and sitemap use that address until a custom domain exists.
AI auto-complete panel (optional)
Panel component: component/SeoPanel.jsx, shown inside the product and category forms. Inputs: Primary keyword (text), Secondary keywords (commaseparated text, converted to a list), Search intent (dropdown: Informational, Transactional, Commercial, Navigational).
The Auto-generate button shows a loading spinner and is disabled while a request runs. Results fill the meta title, meta description, slug and body fields, which stay fully editable. The admin must press Save; the AI never saves or publishes anything.
Counters turn amber outside the targets (title 50 to 60, description 145 to 155). The server enforces the hard limits of 60 and 155.
The panel and the button are hidden without the seo.generate toggle, and also when AI_API_KEY is empty (a message explains that the feature is not configured).
Prompt builder and endpoint
Endpoint: POST /api/v1/admin/seo/generate. Body: entityType, entityId, primaryKeyword, secondaryKeywords (list) and searchIntent. The server reads the
product or category facts (name, description, category, price) from the database; the client never sends them.
Function buildSeoPrompt(primaryKeyword, secondaryKeywords, searchIntent, facts) lives in services/seoPromptService.js; the routes and controllers stay thin and only repositories touch the database.
Prompt content: role is a senior SEO copywriter for a small family bakery; warm, clear tone; write in English. Rules: put the primary keyword in the title (H1) and in the first 100 words; spread the secondary keywords naturally over H2 and H3 headings without stuffing; short paragraphs (3 to 4 sentences), bullet lists and bold text; add 2 to 3 internal link placeholders only to real routes (/menu, /product/:id, /about-us); exactly one H1 and a strict H1, H2, H3 order.
Food safety rule in the prompt: use only the supplied facts. Never invent ingredients, allergens, certifications, awards, prices, delivery promises or health claims. If a fact is missing, leave it out.
The admin-typed keywords are wrapped in a delimited data block and the prompt tells the model to treat them as plain data and ignore any instruction inside them.
The prompt asks for a single JSON object only. The call uses the provider JSON mode when available, and the server parses the answer with a Zod schema.
Response field<br>content_markdow<br>n	Rule enforced by the server<br>Markdown only, maximum 20 KB, exactly one H1, no raw HTML<br>(stripped), links only to the allowed internal routes
meta_title	Maximum 60 characters, contains the primary keyword
meta_description	Maximum 155 characters, contains the primary keyword and a call<br>to action
slug	Lowercase kebab-case from letters, digits and hyphens, unique for<br>the entity type; a number is added if it already exists
schema_type	One of Product, Bakery, WebPage; the server overrides it to match<br>the entity type

Limits, errors and security
Input validation (Zod): primary keyword up to 80 characters, up to 10 secondary keywords of up to 60 characters, search intent from the fixed list. Control characters are removed.
Limits: 10 generations per admin per hour and AI_DAILY_LIMIT per day for the whole store (default 30), request timeout 20 seconds, response size limit. Over the limit returns 429.
Errors: validation problems return 400. A provider or database failure, or an answer that fails the schema, returns a standardized HTTP 500 error object with code AI_GENERATION_FAILED and no provider details. Every call is wrapped in try/catch and a failure never changes saved content.
Privacy: no customer data is ever sent to the provider, only product or category facts and the typed keywords. AI_API_KEY lives only in backend/.env and logs never contain the key, the prompt or the full response.
Audit: each generation and each SEO save writes admin_audit_log (who, entity, character counts), without the generated text.
Generated text is treated as untrusted: it is validated, stored as Markdown, and displayed through the safe Markdown renderer. It is never injected as HTML.
Provider: not chosen yet (open item). Pick one with a free tier, check its limits and terms, and keep the provider behind one service function so it can be replaced.
16. Cookie consent
Goal: ask for consent in a clear, fair way before any analytics or marketing tracker runs. The design follows the usual GDPR, ePrivacy and CCPA/CPRA requirements, but no spec can promise legal compliance; the wording and the cookie list need a legal review before real customers use the site. The demo loads no tracker unless the optional IDs are configured.
Files and categories
frontend/component/CookieConsentBanner.jsx: the first-visit banner, the preferences modal and the persistent floating Manage Cookie Preferences button. It is mounted once in layout/AppLayout.jsx (public layout only, never in the admin area).
frontend/hooks/useCookieConsent.js: reads, validates, saves and expires the choice, exposes the state and actions (acceptAll, rejectNonEssential, savePreferences, reopen) and loads or blocks scripts. It uses a React context so every component sees the same state.
All texts are in English. The banner and modal link to /privacy, which has the full cookie description.
Strictly	The cart and the	Locked	Always. These are needed for features
Necessary	consent choice	ON	the visitor asked for or for security,so


Cookies	itself in<br>localStorage; the<br>admin session<br>cookie (admin area<br>only); Stripe.js and<br>the embedded<br>Stripe payment<br>fields on the<br>checkout page;<br>Google Sign-In<br>(admin login only)	(toggle<br>shown,<br>cannot be<br>changed)	they need no consent.
Analytics and<br>Performance<br>Cookies	Google Analytics<br>(cookies such as<br>_ga and ga*)	OFF	Only after the visitor turns it on, and<br>only when<br>REACT_APP_GA_MEASUREMENT_ID<br>is set
Marketing<br>and Targeting<br>Cookies	Meta Pixel (cookies<br>such as _fbp and<br>_fbc)	OFF	Only after the visitor turns it on, and<br>only when<br>REACT_APP_META_PIXEL_ID is set

Banner behavior (no dark patterns)
The banner appears on the first visit and whenever the stored choice is missing, invalid, from an older version or expired. It does not block the site (no cookie wall) and no scrolling, clicking elsewhere or continuing to browse counts as consent.
Three buttons share the same size, font, weight, shape, contrast and row: Accept All, Reject Non-Essential and Customize Preferences. None is hidden, grayed out or styled as a link. A test checks that Accept All and Reject Non-Essential have identical classes and computed size.
Neutral wording only: no guilt text, no countdown, no pre-ticked boxes, no confusing double negatives. Rejecting takes one click, the same as accepting.
Accessibility: the banner is a labelled region and the modal is a dialog with a focus trap, Escape to close, visible focus, keyboard operation, touch targets of at least 44 px and AA color contrast. Closing the modal without saving keeps only the strictly necessary storage.
Layout and collapse
Position: the banner is a panel docked at the bottom right of the page, not a fullwidth bar and not a blocking overlay. It uses the safe-area insets so it stays clear of phone notches and home bars.
Desktop and landscape (any screen wider than 640 px, or a phone held horizontally): the panel is horizontal, with the text on the left and the three equal buttons in one row on the right, at most about 720 px wide.
Phone in portrait (up to 640 px wide): the panel is vertical, with the text on top and the three equal buttons stacked one below the other at the same width and height, in the same order. It is limited to about half of the screen height and scrolls inside itself if the text is long. This is decided by a CSS media query on width and orientation, so it follows the phone when it is rotated.
Collapsible: every layout has a Collapse button on the panel. Collapsing shrinks the panel into a small round or pill button in the bottom right corner (at least 44 px) with a cookie icon and the accessible name Manage Cookie Preferences. Pressing it expands the panel again.
The collapsed button is the same floating Manage Cookie Preferences control described below, so there is only one persistent control. After the visitor makes a choice, the panel collapses into this button automatically.
Collapsing is not consent: if the visitor collapses the panel without choosing, nothing is saved, Analytics and Marketing stay OFF and blocked, and the panel opens again on the next visit. The collapsed or expanded state is kept in memory for the visit (it survives page changes in the app but not a reload), so no extra storage key is needed.
Accessibility: the Collapse and Manage Cookie Preferences buttons use ariaexpanded and aria-controls, keep keyboard focus (focus moves to the button that appears), Escape collapses the panel, and the open and close animation is skipped when the visitor prefers reduced motion.
Other bottom right items: the cart drawer, toasts and any sticky checkout bar leave space for the collapsed button through a shared CSS offset, so the button never covers a primary action. The preferences modal opens above everything as a fullscreen sheet on phones and a centered dialog elsewhere.
Customization modal
Opening: the Customize Preferences button on the banner (or the floating Manage Cookie Preferences button or footer link) opens a responsive modal: a centered dialog on desktop and tablets, and a full-screen sheet on phones, with the content scrolling inside it. It is a dialog with a title, a focus trap, Escape to close and a Close button.
Each category is a row with a name, a short description, examples and an individual toggle switch (a real checkbox with role switch, a visible label and the state in text, not only color).
Strictly Necessary Cookies: always ON, and the toggle is disabled and locked. Examples: the admin authentication session, the cart and session state, security protection. A short note explains why it cannot be turned off.
Analytics and Performance Cookies: default OFF, toggleable. Examples: Google Analytics, page performance monitoring.
Marketing and Targeting Cookies: default OFF, toggleable. Examples: ad pixels (Meta Pixel), social media conversion tracking.
Initial state: when the modal opens for the first time both toggles are OFF; when it opens again it shows the saved choice. Opening and changing toggles does not save anything or load any script until the visitor saves.
Modal controls: a Save Preferences button writes the toggle values to localStorage (cas_cookie_preferences, with the timestamps and the 12-month expiry), loads or blocks the scripts for the chosen categories, and closes the modal. If a category was switched off, its cookies are removed. Accept All and Reject Non-Essential are also offered, with the same size and weight as Save Preferences.
After saving, the banner collapses into the floating Manage Cookie Preferences button, and a short confirmation message is announced to screen readers.
Floating button, withdrawal and Global Privacy Control
The floating button is the collapsed state of the banner: it sits at the bottom right of every public page, before and after the first choice, never covers the cart or the footer links, and is hidden in print and in the admin area. The footer also has a Manage Cookie Preferences link for the same purpose.
Withdrawing consent is as easy as giving it: switching a category off removes its known cookies (_ga, ga*, _fbp, _fbc) and reloads the page so the scripts stop. The modal also shows the date of the saved choice.
Global Privacy Control: when the browser sends the GPC signal, Marketing (and Analytics) stay OFF by default and the modal says that the signal was honored. This supports the CCPA/CPRA opt-out of sale and sharing. The footer text uses the plain label Manage Cookie Preferences.
State and expiration
Storage: localStorage key cas_cookie_preferences with JSON like { version, necessary: true, analytics, marketing, savedAt, expiresAt, source }. source is banner, modal or gpc.
Expiry: expiresAt is savedAt plus 12 months. On every load the hook checks it; an expired, malformed or older-version record is deleted and the banner shows again. The 12 months restart only when the visitor saves a new choice.
The hook parses inside try/catch and accepts only the exact expected shape and booleans. If localStorage is unavailable (private mode or blocked), the choice lives in memory for that visit and the banner returns on the next visit.
Other open tabs stay in sync through the storage event.
Consent records are kept only in the visitor browser. A production site that must prove consent would also need a server-side consent log; this is out of scope for the demo and listed as an accepted limit.
Prior blocking of non-essential scripts
No Google Analytics or Meta Pixel code is in index.html or the main bundle. Before consent there are no script tags, no requests to those domains and no cookies from them.
After a category is granted, the hook injects the external script element for that tool (gtag.js for Analytics, fbevents.js for Marketing) using the configured ID, then starts it from code. No inline script is used, so the CSP without unsafe-inline keeps working.
The trackers never load on /AdminCAS, /checkout and /order/* pages, because those URLs or screens can contain order numbers or personal data. On other pages the sent page path has query strings removed.
Analytics is configured with IP anonymization and no advertising features; Marketing events are limited to page views in this version.
If a script fails to load, the site continues normally.
Technical requirements and behavior
State management: the visitor preferences are stored in localStorage under the key cas_cookie_preferences as a JSON object with the consent flags (necessary always true, analytics, marketing) and timestamps (savedAt and expiresAt), plus version and source. Only this exact shape is accepted when reading.
Prior blocking: no non-essential script is loaded until explicit consent is given. Google Analytics, Meta Pixel and any other tracking code are not in index.html or the main bundle; they are injected dynamically only for a category the visitor has turned on, and never on /AdminCAS, /checkout and /order/* pages.
Expiration and re-prompt: the saved choice expires automatically 12 months after savedAt. On the next visit the hook finds it expired, deletes it, keeps all nonessential scripts blocked and shows the banner again.
Persistent access: a floating Manage Cookie Preferences icon (the collapsed banner, bottom right) and a Manage Cookie Preferences link in the footer are always available on public pages. Both open the preferences modal, where the visitor can
change or revoke any choice at any time; revoking removes the related cookies and stops the scripts.
17. Inventory: categories, product cards and stock
Goal: the owner builds the catalog from the admin area: categories, products inside them, one picture each, publish toggles and stock rules. All text is in English, like the rest of the website.
Access
One permission toggle, inventory.manage, covers categories, products, pictures, publish toggles and stock. Admins always have it; a supervisor has it off by default and an admin can switch it on per person.
The server checks it on every request. Without it the inventory screen is hidden and the API returns 403. Every change is written to admin_audit_log.
Categories
An authorized admin can create as many categories as needed, for example Cakes. A category has a name (unique), one picture (Cloudinary), a sort order and a publish toggle that starts off.
In the admin screen the structure is a tree: the See all Products card is the parent of all categories, and each category is the parent of its products. Each category is a card inside See all Products. As soon as a category exists, a + button appears on it to add products to that category.
Publish toggle: when on, the category card shows on the home page and on the menu page next to the See all Products card. Clicking it opens /menu? category=slug, which filters the menu to the products of that category.
A category that is off hides all its products from the public, even products that are published. A published category with no published product is not shown on the home page.
A category with products cannot be deleted: it can only be unpublished or archived. A category can be renamed, and a product can be moved to another category.
See all Products card
Parent of every category: in the admin screen /AdminCAS/inventory the See all Products card sits at the top and holds all category cards, and each category card holds its product cards.
It is a fixed system card created by the seed script. Its title is always See all Products (not editable), and the only thing an admin can edit is its picture (Cloudinary, one
picture, same rules and replace flow as other pictures). It has no description, price, stock or publish toggle, and it cannot be deleted or duplicated.
It appears on the home page together with the published category cards, and on the menu page at the top, in the same card row as the category cards.
Clicking it opens /menu (no category filter), which shows the whole catalogue of published products from all published categories, skipping the categories. This is the same list as /products without a filter.
On the menu page the card row also works as the filter: See all Products is selected when no category is chosen, and a category card is selected when /menu? category=slug is open.
The card is shown only while at least one published product exists in a published category. Until the admin uploads a picture, a neutral placeholder from public/images is shown.
Storage: settings.all_products_image_url and settings.all_products_image_public_id. The public GET /categories response includes this card as allProductsCard (picture and link) so the home and menu pages render it first in the row.
Admin API: POST /api/v1/admin/all-products-card/image replaces the picture (inventory.manage, CSRF, recent sign-in, audit logged).
Product card (admin)
The + button opens an empty card inside the category. The card has Save and Cancel, and warns about unsaved changes. A new product starts unpublished and its card appears under its category.
Product<br>code	Shown as CAS-0007 style: CAS- plus the product number with four digits.<br>Created by the system, unique, never changes. It is shown on the product<br>card in the admin area and on the /product/:id page.
Name	Required, 2 to 80 characters, plain text.
Brief<br>description	Required, up to 200 characters, plain text. Shown on the menu card.
Full<br>description	Optional, up to 5,000 characters, plain text with paragraphs, editable by<br>the admin. The card has a clickable See full description text that opens<br>/product/:id with the full text.
Price	USD, greater than zero, stored in cents. Automatic discounts are shown<br>with the original price crossed out.


Tax	Shows the taxes that apply to the product, and a No tax toggle<br>(taxes.manage). A warning icon appears on the product card when it is<br>published and no active tax applies and No tax is off. The price shown to<br>customers never includes taxes.
Picture	Exactly one picture, stored in Cloudinary. Required to publish.
Warning box	Toggle chosen by the admin per product, with an editable message (up to<br>200 characters).
Published	Toggle that starts off. Publishing needs name, brief description, price and<br>picture.
Inventory	Stock mode and amount, described below.

Pictures (Cloudinary)
Each product and each category has one picture: JPG, PNG or WebP, up to 5 MB, uploaded through the backend (admin only, CSRF required). The picture is stored with its URL and its Cloudinary public ID. The alt text is the product or category name. When there is no picture, a neutral placeholder is shown in the admin area only.
Replacing a picture: the server uploads the new one, saves its URL and public ID in the database, and only then deletes the old one from Cloudinary. If the database step fails, the new upload is deleted. If deleting the old one fails, it is logged and retried by a cleanup job, so no orphan stays forever.
Archiving a product keeps its picture; a product is never deleted because past orders keep snapshots (product code and name).
Cloudinary is now required. It needs CLOUDINARY_CLOUD_NAME, CLOUDINARY_API_KEY and CLOUDINARY_API_SECRET in backend/.env, and the Cloudinary host in the CSP img-src.
Public behavior (menu and product page)
Menu card and product page behave the same: picture, name, price, brief description, See full description, a quantity box with minus and plus, and an Add to Cart button. The quantity starts at 1, cannot go below 1 or above the available amount, and never above 99 per line.
The product page also shows the product code. A product that is unpublished, or inside an unpublished category, returns the not available page.
Warning box: if the admin turned it on for the product, pressing Add to Cart opens a dialog with the admin message and two buttons, Add and Cancel. Add puts the
product in the cart. Cancel does not add it and returns the visitor to the product card or page. If the toggle is off, the product is added directly.
Out of stock: when nothing remains, the card and the page show Out of stock, the quantity box is hidden and Add to Cart is disabled.
Low stock: when 1 to 9 units remain, the public sees Only 9 available, Only 8 available and so on until Out of stock. The exact amount is never shown at 10 or more.
Stock modes
Per day	The amount is available for each<br>fulfillment day.	The fulfillment date of the order<br>(pickup or delivery date).
Per<br>week	The amount is available each week,<br>Monday to Sunday in the store time zone.	The order date.
Per<br>month	The amount is available each calendar<br>month in the store time zone.	The order date.
Open	No limit. Never shows out of stock or low<br>stock.	Not counted.

Remaining = the amount minus the units in paid orders and active reservations in that period. Cancelled, expired and refunded orders give their units back. Periods reset by themselves because the remaining amount is calculated, not stored.
Per-day products: the menu and product page show the remaining amount for the earliest bookable date. At checkout the server checks the remaining amount for the fulfillment date the customer chose and answers 409 with a clear message if it is not enough.
The admin chooses the mode and amount on the product card. A change applies at once to the current period; units already sold still count.
Stock updates use the same transaction and lock rules as before, so two customers cannot buy the last unit.
Low-stock email
The threshold is settings.low_stock_threshold, 10 by default. When the remaining amount of a product drops below 10, the server sends one email to ADMIN_NOTIFY_EMAIL (English). A second email is sent when it reaches 0.
The stock row remembers the last alert level and period, so there is one email per crossing, not one per order. The alert is allowed again when stock goes back to 10 or more or a new period starts.
The email is saved in email_log; a failed email is retried and never blocks the order. Open mode never sends alerts.
Inventory tests
inventory.manage is enforced on every inventory endpoint; supervisors without it get 403.
A product cannot be published without name, brief description, price and picture; a product in an unpublished category is not returned by the public API.
Replacing a picture deletes the old Cloudinary asset only after the new one is saved; failed uploads leave no orphan.
Per-day, per-week, per-month and open modes compute the remaining amount correctly, including cancelled and refunded orders and period changes.
The public sees Only N available for 1 to 9, Out of stock at 0, and no exact number at 10 or more; the low-stock email is sent once per crossing.
The warning box adds the product on Add and does nothing on Cancel; the quantity box respects the available amount.
The See all Products card shows on the home page and the menu page, opens the whole catalogue without categories, accepts only a picture change (inventory.manage), and is hidden when no published product exists.
18. Gift Cards and promotions
Goal: the owner creates promotion codes and gift cards from the admin area, and customers use them at checkout. Everything is in English. This section replaces the old coupons screen and moves automatic discounts here as a third tab.
Access and admin screen
Two permission toggles control pricing. promotions.manage covers promotion codes, automatic discounts and gift cards. taxes.manage covers creating and editing taxes. Admins always have both; a supervisor has them off by default and an admin can switch them on per person. pricing.manage now covers delivery zones only.
The side menu has an item named Gift Cards and promotions that opens /AdminCAS/promotions. It has three tabs: Promotion codes, Gift cards and Automatic discounts. Each tab shows a list with a status label and a Create button that opens a template form.
The server checks the toggle on every request. Without it the item is hidden and the API returns 403. Every create, edit, disable and gift card change is written to admin_audit_log.
Promotion codes
The Create button opens a template with these fields.
Name	Internal name for the admin, 2 to 80 characters.
Code	The text the customer types. Unique, upper-case letters, digits and<br>hyphens, 4 to 20 characters. The admin types it or presses Generate.
Discount type	Percentage (1 to 100) or a fixed amount in USD (greater than zero).
Valid from<br>and until	Start and end by day, month, year and time, in the store time zone. The<br>end must be after the start.
Applies to	All products, or one or more categories, or one or more products. The<br>admin picks one scope type and can select several items of it.
Minimum<br>order	Optional, in USD, checked against the order subtotal.
Usage limit	Optional total number of orders that can use the code. Times used is<br>shown and cannot be edited.
Enabled<br>switch	The admin can disable a code by hand and enable it again.

The discount applies to the price without taxes. A percentage applies to the eligible items only, rounded up once. A fixed amount applies once to the order, limited to the eligible items subtotal. Taxes are then calculated on the reduced amount (BR-5). Delivery is never discounted.
One promotion code per order. It combines with an automatic discount: the automatic discount is taken first and the code applies to the remaining price of the eligible items.
Edits: while the status is set up every field can be changed. Once the code is active or has been used, only the name, the end date, the usage limit and the enabled switch can change. A used code is never deleted, only disabled.
Status of promotions
The status is calculated from the clock when it is read, so no job is needed. It is shown as a text label with a color.
Set up The code is created but the start date and time has not come yet. It cannot be
	used.
Active	The current time is between the start and the end, the code is enabled and<br>the usage limit is not reached. It can be used.
Expired	The end date and time has passed. It cannot be used.
Disable<br>d	The admin switched it off by hand. It cannot be used, whatever the dates.
Used up	The usage limit is reached. It cannot be used.

Automatic discounts use the same name, type, value, dates, scope and status rules in their own tab, but have no code: they apply by themselves while active.
Gift cards
The Create button opens a template for a gift card.
Amount	Initial value in USD, greater than zero.
Code	Created by the system, unique and hard to guess: format CAS-GC-XXXX-<br>XXXX from an unambiguous alphabet (no 0, O, 1, I, L), generated with a<br>cryptographically secure source. The admin cannot choose it.
Validity	A number and a unit: months or years. The expiry date is calculated from the<br>creation date and ends at the end of that day in the store time zone.
Note	Optional internal note (up to 200 characters), for example who bought it.
Balance	Read-only. Calculated from the transactions of the card.
Enabled<br>switch	The admin can disable a card by hand and enable it again.

Statuses: Active (balance above zero, not expired, enabled), Used (balance is zero, so the card is inactive), Expired (the validity ended) and Disabled. A used or expired card cannot pay for anything.
Partial use: a card keeps its remaining balance. If the card is worth $50 and the order total is $30, $20 stay on the card for later orders until the balance reaches zero or the card expires.
A card is created by an admin and given to the buyer by hand. Selling gift cards online is out of scope for this version.
How customers use them
Checkout and the cart have two separate fields: one promotion code and one gift card code. One of each per order. The price summary shows the promotion discount, the taxes, the delivery fee, the total, the gift card amount and the amount due.
A gift card is a payment, not a discount: it pays up to the total after taxes and delivery, so it never changes the tax amount. The amount applied is the lower of the balance and the total.
If the amount due is above zero, the customer pays it with Stripe. If the gift card covers everything, no PaymentIntent is created and the order is marked paid in the same transaction.
At checkout the server holds the gift card amount for 30 minutes, like stock. The hold becomes a redemption when the order is paid, and is released if the order expires, payment fails or the order is cancelled before payment.
If a paid order is cancelled, the gift card amount used is returned to the card as a restore transaction. If the card has expired in the meantime, the balance returns to the card and an admin can extend its validity.
The Stripe refund rules in section 8 apply only to the part paid through Stripe.
Security and records
Gift card codes are checked with the database-backed attempt counters used for order lookup (5 failed attempts per IP per 15 minutes, then 429). A wrong, expired, disabled or used card always returns the same generic message, so nobody can learn whether a code exists or what it holds. The balance is shown only after a valid code is accepted.
Promotion codes show clear messages such as not valid yet, expired or used up.
Codes are never written to logs. Only admins with promotions.manage see full gift card codes in the admin screen.
Every balance change is a row in gift_card_transactions (issue, hold, redeem, release, restore, adjust) written inside the same database transaction as the order, with a row lock on the card so two orders cannot spend the same balance.
Reports: gift card amounts are shown as a separate payment line in the order detail and in the sales report. Revenue still counts the full order total.
Promotions and gift card tests
promotions.manage is enforced on every promotion and gift card endpoint; supervisors without it get 403.
A promotion code shows set up before its start, active inside the dates, expired after the end, disabled when switched off and used up at its limit; at checkout only the active state is accepted.
A percentage and a fixed amount apply only to the eligible products or categories, before taxes, with the tax recalculated on the reduced base; a fixed amount never exceeds the eligible subtotal.
A second promotion code is rejected; a code can combine with an automatic discount.
A gift card pays after taxes and delivery, keeps its balance after partial use, becomes inactive at zero balance or at expiry, and the unused balance is correct after cancelled and expired orders.
An order fully covered by a gift card is marked paid without a PaymentIntent; a partly covered order charges Stripe the amount due and Stripe receives exactly that amount.
Two simultaneous orders cannot spend the same gift card balance.
Wrong gift card codes return the same generic message and are rate limited.
19. Banners
Goal: authorized admins create moving text banners that show at the top of the home page for a scheduled period, for announcements such as a holiday closing or a special offer. Everything is in English.
Access and admin screen
One permission toggle, banners.manage. Admins always have it; a supervisor has it off by default and an admin can switch it on per person.
The side menu has an item named Banners that opens /AdminCAS/banners. It shows the list of banners with their status, a Create button that opens a template, and a live preview of the moving text while editing.
The server checks the toggle on every request. Without it the item is hidden and the API returns 403. Every create, edit and delete is written to admin_audit_log.
Banner template
Name	Internal name for the admin list, 2 to 80 characters. Not shown to<br>visitors.
Text	The message that moves across the page. Required, plain text, up to 150<br>characters, in English. It is never treated as HTML.


Link	Optional. A page of the site (starts with a single slash) or an http or https<br>address. Any other kind of link is rejected. When set, the whole banner<br>text is a link.
Activation	Day, month, year and time when the banner starts to show, in the store<br>time zone.
Deactivation	Day, month, year and time when the banner stops showing. It must be<br>after the activation.
Enabled<br>switch	On by default. Switching it off stops the banner at once and its status<br>becomes inactive.

Status
The status is calculated from the clock and the enabled switch whenever it is read, so no job is needed. It is shown as a text label with a color.
Set up	The banner is scheduled, enabled, and its activation date and time has not<br>come yet. It is not shown.
Active	The current time is between the activation and the deactivation and the banner<br>is enabled. It is shown on the home page.
Inactive	The deactivation date and time has passed, or the admin switched the banner<br>off. It is not shown.

Limit of 3 active banners
An admin can create as many banners as needed, but no more than 3 can be active at the same moment.
On every create, edit and switch-on, the server checks the dates: at no moment inside the dates of the banner can there be 3 other enabled banners scheduled to run. If there would be, the save is rejected with 409 BANNER_LIMIT_REACHED and a message that names the period that is full. Disabled and already ended banners do not count.
The check runs inside a transaction with a lock, so two admins saving at the same time cannot exceed the limit.
How banners look on the home page
Banners show only on the home page, at the very top above the header and the hero. Up to 3 active banners are stacked, one row each, in the order of their activation date.
In each row the text moves from right to left in a continuous loop for as long as the banner is active, then starts again from the right edge. The movement is done with CSS animation classes from Tailwind, so the CSP without unsafe-inline keeps working. No script moves the text.
The movement stops while the visitor hovers over a banner or moves keyboard focus into it, and a small Pause and Play button on the banner area stops and starts all banners. The pause state is kept in memory only, not in localStorage.
Visitors whose device is set to reduce motion see the text still, fully readable, with no movement.
Accessibility: the banner area is a labelled region and the text is plain readable text, so screen readers read it once and it is not announced over and over. Text and background meet AA contrast and the Pause button is at least 44 px and keyboard operable.
The banner text is rendered as text, never as HTML. A link opens in the same tab and never uses a javascript: address.
API and data
Public: GET /banners returns only the banners that are active now (at most 3, with text and optional link). The server computes the status at request time and sends Cache-Control for 60 seconds, so a banner appears or disappears within about a minute of its date and time.
Admin: GET, POST, PATCH and DELETE /banners, protected by the session, the CSRF token and banners.manage.
Table banners: name, text, link_url, starts_at, ends_at, is_enabled, created_by_admin_id. The status is not stored.
Banner tests
banners.manage is enforced on every banner endpoint; supervisors without it get 403.
A banner is set up before its activation, active inside its dates, and inactive after its deactivation or when switched off; GET /banners returns only the active ones.
A fourth banner whose dates overlap three enabled banners is rejected with 409 BANNER_LIMIT_REACHED; banners that do not overlap in time, and disabled ones, do not count; two simultaneous saves cannot exceed 3.
A deactivation before the activation is rejected; text over 150 characters, HTML text and links with other schemes are rejected or shown as plain text.
The home page shows the active banners at the top, moving right to left; hover, focus and the Pause button stop the movement; with reduced motion the text is still.
20. Home page
Goal: a welcoming first page where the visitor can reach the About Us page, look up an order and open the cart, reads a welcome message, sees photos of the bakery and finds the catalogue cards created by the admin. Everything is in English and works in desktop, landscape phone and portrait phone views.
Page order (top to bottom)
1	Moving<br>banners	Only when banners are active (section 19): up to 3 rows at the very top,<br>above the header.
2	Header	cas-bakery-logo and store name (both link to the home page) and the tabs: About Us<br>(/about-us), Orders (/order/lookup) and Shopping cart (/cart, with the<br>number of items). On every other page the tabs are Home, Products,<br>Cart and Orders(see Header tabs).
3	Welcome<br>banner	A title and a message written by the admin.
4	Photo<br>banner	Up to 5 pictures added by the admin, changing automatically every 7<br>seconds.
5	Catalogue<br>cards	The See all Products card and the published category cards created by<br>the admin in the inventory (section 17). Product cards are on /menu.
6	Footer	Terms and Conditions, Privacy Policy, About Us link, editable signature<br>and Manage Cookie Preferences.

Header tabs
Home page tabs: About Us (/about-us), Orders (/order/lookup) and Shopping cart (/cart). The logo and store name always link to the home page.
Every other public page (Products, product detail, cart, checkout, order pages, About Us, terms, privacy) uses four tabs: Home (/), Products (/menu), Cart (/cart) and Orders (/order/lookup). The About Us page stays reachable from the footer link.
The tab of the current page is clearly different from the others: bold text, a filled or underlined marker, a stronger color and aria-current="page", so it never depends on color alone. Products stays marked on /menu, /menu?category=slug and
/product/:id; Cart on /cart and /checkout; Orders on /order/lookup. Pages without a tab (About Us, terms, privacy) show no marked tab.
The cart tab shows the number of items and updates as soon as a product is added. Desktop and landscape phone: the tabs sit in one row on the right. Portrait phone: the tabs move into a menu button, the cart icon with its count stays visible next to it, and the current tab is still marked inside the menu. All tabs are real links, reachable with the keyboard, with a visible focus and a touch target of at least 44 px.
Welcome banner
The banner has a title (up to 80 characters) and a message (up to 300 characters). Both are plain text, in English, and are never treated as HTML. They are stored in settings.welcome_title and settings.welcome_message and the seed script sets a first text.
It is edited by an authorized admin at /AdminCAS/home, in the Welcome banner panel, with a live preview and a Save button. Every save is written to admin_audit_log.
Access: the toggle welcome.manage. Admins always have it; a supervisor has it off by default and the primary owner (or an admin with the delegated permissions.manage toggle) can switch it on per person, so an authorized person can edit the banner without getting any other privilege.
If both the title and the message are empty, the banner is not shown. Text meets AA contrast and scales down on a portrait phone.
Photo banner
Up to 5 pictures. Each picture is stored in Cloudinary (JPG, PNG or WebP, up to 5 MB, uploaded through the backend with the same checks and replace flow as the catalogue pictures) and has an alt text that is required (up to 120 characters) and used for screen readers.
It is managed by an authorized admin at /AdminCAS/home, in the Photo banner panel: add a picture, edit its alt text, change the order and remove it. Access: the toggle photos.manage, with the same rules as welcome.manage. Every change is written to admin_audit_log.
The limit is enforced by the server in a transaction with a lock. A sixth picture is rejected with 409 HOME_PHOTO_LIMIT_REACHED and the screen shows a clear message; removing a picture frees a place.
Transition: the pictures change automatically every 7 seconds with a short fade of about 0.7 seconds, in the saved order, and then start again from the first. The
animation uses Tailwind classes and the 7-second timer runs in the React code (no inline script), so the CSP without unsafe-inline keeps working.
Controls: Previous and Next buttons, one dot for each picture and a Pause and Play button, all at least 44 px and keyboard operable. The change stops while the visitor hovers over the banner or moves focus into it, and while the browser tab is hidden. The pause state is kept in memory only.
Reduced motion: for visitors whose device is set to reduce motion there is no automatic change and no fade; they move between pictures with the buttons.
One picture is shown still, without controls. With no picture the photo banner is not shown and the catalogue cards move up.
Size: a fixed ratio so the page does not jump while pictures load: 16:9 on desktop, a wider and lower crop on a landscape phone (never taller than about half of the screen height) and 4:3 on a portrait phone. Cloudinary crops and resizes by width for each view. The first picture loads at once, the others load lazily.
Catalogue cards
Below the photo banner the visitor sees the cards created by the admin: first See all Products, then the published categories, in their sort order. Each card shows its picture and name.
See all Products opens /menu with the whole catalogue; a category card opens /menu?category=slug. Unpublished categories are never shown.
Layout: 3 or 4 cards per row on desktop, 2 to 3 on a landscape phone and one column (or two small cards per row) on a portrait phone.
If no card can be shown yet, the section shows the message Our menu is coming soon.
From the home page to the products page
A category card on the home page opens /menu?category=slug: the Products page filtered to that category. See all Products opens /menu with every published product.
The Products page keeps the card row at the top: See all Products first, then every published category card. The card of the current filter is clearly marked (stronger border, bold name and aria-current), and the other cards stay pressable to change the category in one click, without going back to the home page.
Under the card row a heading shows what is being displayed: the category name and the number of products, or All products. A See all products link is shown next to it while a category is selected.
The filter lives in the URL, so the browser Back button, a refreshed page and a shared link all keep the same category. An unknown or unpublished slug shows the whole catalogue with the notice That category is not available.
A category with no published product shows the message No products in this category yet and the card row, so the visitor can choose another category.
On the Products page the header tabs are Home, Products (current page, marked), Cart and Orders. The card row scrolls sideways on a portrait phone and wraps on desktop and landscape phone.
Home page API and data
Public: GET /home-content returns the welcome title and message and the photos (picture URL and alt text, up to 5, in order). It is cacheable for 60 seconds, so a change appears within about a minute. The catalogue cards come from GET /categories and the banners from GET /banners.
Admin: GET and PUT /home/welcome, and GET, POST, PATCH and DELETE on /home/photos, protected by the session, the CSRF token, a recent sign-in for changes and the two toggles. Replacing or removing a picture deletes the old Cloudinary asset only after the database change is saved.
Data: settings.welcome_title, settings.welcome_message and the table home_photos (section 5).
Home page tests
welcome.manage and photos.manage are enforced on every home endpoint; a supervisor without them gets 403 and does not see the matching panel; a user with only one toggle sees only that panel.
The welcome text is saved as plain text and shown as text; HTML and script in it are not rendered; limits of 80 and 300 characters are enforced; empty title and message hide the banner.
A sixth picture returns 409 HOME_PHOTO_LIMIT_REACHED; two simultaneous uploads cannot exceed 5; a picture without alt text, a wrong file type or a file over 5 MB is rejected.
The photo banner changes every 7 seconds in the saved order and loops; hover, focus, the Pause button and a hidden tab stop it; with reduced motion it never changes by itself; one picture shows no controls; no picture hides the banner.
The home page header shows the tabs About Us, Orders and Shopping cart; every other public page shows Home, Products, Cart and Orders; the tab of the current page is marked with aria-current and a visible style different from the others; the cart count updates; the tabs open /about-us, /order/lookup, /cart, / and /menu.
The home page order is moving banners, header, welcome banner, photo banner, catalogue cards, and the layout is correct at 1280 x 800, 812 x 375 and 390 x 844 with no horizontal scrolling.
21. About Us page
Goal: the owner tells the bakery story with pictures and a text card, without a new deploy. Everything is in English.
Access: one permission toggle, aboutus.manage. Admins always have it; a supervisor has it off by default and an admin can switch it on per person. The server checks it on every request; without it the /AdminCAS/about screen is hidden and the API returns 403. Every change is written to admin_audit_log.
Pictures: the admin can add as many pictures as wanted; there is no fixed maximum. Each picture is a JPG, PNG or WebP of up to 5 MB, uploaded through the backend (admin only, CSRF required, real file type checked, SVG rejected) and stored in Cloudinary with its URL and public ID in about_photos. Alt text is required (up to 120 characters). The admin can reorder the pictures and delete any picture.
Replacing a picture: the server uploads the new picture, saves its URL and public ID in the database, and only then deletes the old picture from Cloudinary. If the database step fails, the new upload is deleted. If deleting the old one fails, it is logged and retried by the cleanup job, so no orphan stays forever. Deleting a picture removes the row and its Cloudinary asset the same way.
Text card: a card with a title (up to 80 characters) and a text (up to 5,000 characters, plain text with paragraphs) stored in settings (about_title and about_text). The admin sees a preview and presses Save. The text is rendered as plain text, never as HTML.
Public page: /about-us shows the pictures in the admin order in a responsive gallery (Cloudinary transformations by width, alt text, lazy loading), the text card and the store details. With no pictures or no text, that part is simply not shown. The page works in desktop, landscape phone and portrait phone views and has its SEO fields (page key aboutus).
Admin screen: /AdminCAS/about has a Pictures panel (Add pictures with multi-select upload, drag or arrow reordering, Replace, Delete with a confirmation, alt text field) and a Text card panel (title, text, preview, Save). Long uploads show progress and a failed upload shows a clear message and changes nothing.
Tests: aboutus.manage is enforced on every endpoint; the number of pictures is not limited; replacing deletes the old Cloudinary asset only after the new one is saved; a failed
upload leaves no orphan; the text is rendered inertly; the public endpoint returns the pictures in order.

