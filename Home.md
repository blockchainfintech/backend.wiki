- python w/ flask as a wsgi server
- SQLAlchemy as ORM w/ sqlite
- flask_restful
- endpoints
    - http://../congestion
        - GET?lat1=y&long1=z&lat2=owo&long2=uwu
            - gets all nodes between lat1,long1 (top left) and lat2, long2 (top right)
            - returns JSON in format: `{ "nodes": [ { node objects } ] }` - see database.py for structure of node object
    - http://../congestion_estimate
        - GET?lat=y&long=z&time=?
            - gets an estimated congestion
    - http://../push_congestion
        - POST {count:z, time:(RFC3339 time), node_id:UUID}, Authorization: Header
        - GPS coords of node should be in database


