#UnsplashAPI Roadmap
See [Unsplash API Documentation for reference](https://unsplash.com/documentation) 

 - Version 0.1 ([reference](https://unsplash.com/documentation#photos))
	- Support for `GET /photos` (with support for `page`, `per_page`, `order_by` arguments)
	- Support for `GET /photos/:id` (with support for `id`, `w`, `h`, `rect` arguments)
	- Support for `GET /photos/random` (with support for `category`, `collections`, `featured`, `username`, `query`, `w`, `h`, `orientation`, `count` arguments)
	- Support for `GET /photos/:id/stats`
	- Support for `GET /photos/:id/download`

- Version 0.2 ([reference](https://unsplash.com/documentation#users))
	- Support for `GET /users/:username` (with support for `w`, `h` arguments)
	- Support for `GET /users/:username/portfolio`
	- Support for `GET /users/:username/photos` (with support for `page`, `per_page`, and `order_by` arguments)
	- Support for `GET /users/:username/likes` (with support for `page`, `per_page`, and `order_by` arguments)

- Version 0.3 ([reference](https://unsplash.com/documentation#collections))
	- Support for `GET /collections` (with support for `page`, `per_page` arguments)
	- Support for `GET /collections/featured` (with support for `page`, `per_page` arguments)
	- Support for `GET /collections/curated` (with support for `page`, `per_page` arguments)
	- Support for `GET /collections/:id`
	- Support for `GET /collections/curated/:id`
	- Support for `GET /collections/:id/photos` and `GET /collections/curated/:id/photos` (with support for `page`, `per_page` arguments)
	- Support for `GET /collections/:id/related`
	- Support for `GET /users/:username/collections` (with support for `page`, `per_page` arguments)