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
        - POST {lat:x, long:y, value:z, id:UUID}, Authorization: Header


