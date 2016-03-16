    ////////////////////////////////////////////////////////////
    // Routes
    ////////////////////////////////////////////////////////////

    # Users
    POST   /users/                     controllers.UserController.createUser()
    POST   /users/login                controllers.UserController.login()
    PUT    /users/:id                  controllers.UserController.updateUser(id: Long)
    GET    /users/:id                  controllers.UserController.getProfile(id: Long)
    DELETE /users/:id                  controllers.UserController.deleteUser(id: Long)

    # Climbs
    POST   /climbs/                   controllers.ClimbController.createClimb()
    GET    /climbs/:id                controllers.ClimbController.getClimbById(id: Long)
    GET    /climbs/:start/:end        controllers.ClimbController.getClimbsInRange(start, end)
    GET    /climbs/                   controllers.ClimbController.getAllClimbs()
    DELETE /climbs/:id                controllers.ClimbController.deleteClimb(id: Long)

    # Routes
    POST   /routes/                   controllers.RouteController.createRoute()
    GET    /routes/:id                controllers.RouteController.getRouteById(id: Long)
    GET    /routes/:lat/:long         controllers.RouteController.getRouteByGPS(lat, long)
    GET    /routes/                   controllers.RouteController.getAllRoutes()
    DELETE /routes/:id                controllers.RouteController.deleteRoute(id: Long)

    ////////////////////////////////////////////////////////////
    // Users Controller
    ////////////////////////////////////////////////////////////

    // Sets user id in session
    // User info contained in POST data
    public static Response createUser();

    // Sets user id in session
    // Authentication info contained in POST data
    public static Response login();

    // Returns JSON in response
    // User info contained in POST data
    public static Response updateUser();

    // Returns JSON in response
    public static Response getProfile();

    // Returns result in response
    public static Response deleteUser();


    ////////////////////////////////////////////////////////////
    // Climbs Controller
    ////////////////////////////////////////////////////////////

    // Returns new climb id in response
    // Climb info contained in POST data
    public static Response createClimb();

    // Returns JSON in response
    // Only climbs for authenticated user are returned
    public static Response getClimbById(unsigned long climbId);

    // Returns JSON in response
    // Only climbs for authenticated user are returned
    public static Response getClimbsInRange(String start, String end);

    // Returns JSON in response
    // Only climbs for authenticated user are returned
    public static Response getAllClimbs();

    // Returns result in response
    // Only climbs for authenticated user can be deleted
    public static Response deleteClimb(unsigned long climbId);


    ////////////////////////////////////////////////////////////
    // Routes Controller
    ////////////////////////////////////////////////////////////

    // Returns new route id in response
    // Route info contained in POST data
    // Only admins can create routes
    public static Response createRoute();

    // Returns JSON in response
    public static Response getRouteById(unsigned long routeId);

    // Returns JSON in response
    public static Response getRouteByGPS(String location);

    // Returns JSON in response
    public static Response getAllRoutes();

    // Returns result in response
    // Only admins can delete routes
    public static Response deleteRoute(unsigned long routeId);