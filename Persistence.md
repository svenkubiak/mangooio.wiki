mangoo I/O comes with a ready-to-use integration into [mongoDB](https://www.mongodb.com/) and leverages [Morphia](https://morphia.dev/) as an ORM.

**Configuration**

To setup a mongoDB connection use the follow configuration values

	[persistence]
		mongo.host = 127.0.0.1
		mongo.port = 27017
		mongo.username = myUsername
		mongo.password = myPassword
		mongo.dbname = myDBname  //DB to connect to
		mongo.authdb = myAuthDB  //AuthDB to use
		mongo.auth = true        //Enable authentication or not
		mongo.embedded = true    //Start In-Memory instance
		mongo.package = models   //Name of the packages where the Morphia models are stored
		
One important value is `mongo.embedded = true`. This will start an embedded mongoDB for local development and testing purposes. Make sure that this is set to false (default) on production environments.

**Morphia**

Morphia makes it easy to model the persitence objects. See the following example.

	@Entity(value = "bookings", useDiscriminator = false)
	public class Booking extends BaseModel implements Serializable {
	    private static final long serialVersionUID = -6100120384019667578L;
	
	    @Reference
	    private User user;
	
	    @Reference
	    private Market market;
	    
	...


@Enity marks a Class as a mongoDB entity. Please refere to the Morphia documentation for more details.

**Datastore**

Once the configuration is done and your models are mapped, you can start working using the Datastore.

    private final Datastore datastore;

    @Inject
    public DataService(Datastore datastore) {
        Objects.requireNonNull(datastore, "datastore can not be null");
        datastore.ensureIndexes();
    }

The datastore already offers some useful methods for working with entites, e.g.

    <T extends Object> T findById(String id, Class<T> clazz);
    <T extends Object> List<T> findAll(Class<T> clazz);
    <T extends Object> long countAll(Class<T> clazz);
    void save(Object object);
    void delete(Object object);
    <T extends Object> void deleteAll(Class<T> clazz);
    void dropDatabase();

For specific queries you can use the fluent Morphia API, using the query() method. See the following example:

	datastore.query().find(Booking.class)
                .filter(Filters.gte("booked", fromDate),
                        Filters.lte("booked", toDate))
                .iterator()
                .toList();
                
**Multiple connections/users**

If you want to setup multiple connection with e.g. multiple users, you need to slightly change the way you retrieve the datastore.

    @Inject
    public DataService(DatastoreProvider datastoreProvider) {
        Objects.requireNonNull(datastoreProvider, "datastoreProvider can not be null");
        datastore = datastoreProvider.getDatastore("readonly");
    }

The passed "readonly" string matches a prefix that you can setup in your configuration.

	[persistence]
		readonly.mongo.host = 127.0.0.1
		readonly.mongo.port = 27017
		readonly.mongo.username = myUsername
		readonly.mongo.password = myPassword
		readonly.mongo.dbname = myDBname  //DB to connect to
		readonly.mongo.authdb = myAuthDB  //AuthDB to use
		readonly.mongo.auth = true        //Enable authentication or not
		readonly.mongo.embedded = true    //Start In-Memory instance
		readonly.mongo.package = models   //Name of the packages where the Morphia models are stored