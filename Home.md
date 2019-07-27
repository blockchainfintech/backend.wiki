- python w/ flask as a wsgi server
- SQLAlchemy as ORM w/ sqlite
- flask_restful
- endpoints
    - http://../congestion
        - GET?lat=y&long=z
            - gets the congestion value at the location lat, long.
    - http://../congestion_estimate
        - GET?lat=y&long=z&time=?
            - gets an estimated congestion
    - http://../push_congestion
        - POST {count:z, time:(RFC3339 time), node_id:UUID}, Authorization: Header
        - GPS coords of node should be in database


