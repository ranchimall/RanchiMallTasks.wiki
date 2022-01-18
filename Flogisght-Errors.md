Interesting

## From node_modules/flocore-node/test/services/db/index.unit.js  

describe('#get', function() {
    it('should get a value from the db', function(done) {
      var get = sandbox.stub().callsArgWith(2, null, 'data');
      dbService._store = { get: get };
      dbService.get('key', function(err, value) {
        if (err) {
          return done(err);
        }
        value.should.equal('data');
        done();
      });
    });

USE dbService._store = { get: get }; in PUT format

## From node_modules/flocore-node/test/services/db/index.unit.js 

describe('#_setVersion', function() {
    it('should set the version', function(done) {
      var put = sandbox.stub(dbService, 'put').callsArgWith(2, null);
      dbService._setVersion(function(err) {
        put.should.be.calledOnce;
        put.args[0][0].toString('hex').should.deep.equal('ffff76657273696f6e');
        put.args[0][1].toString('hex').should.deep.equal('00000001');
        done();
      });
    });
  });