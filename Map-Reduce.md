# POJO Map Reduce

With Spring Hadoop you can write business logic in Plain Old Java
Objects (POJOs), and have the framework adapt them to the underlying
API.  For example:

    public class PojoMapReducer {

        @Mapper
        public void map(String value, Map<String, Integer> writer) {
            StringTokenizer itr = new StringTokenizer(value);
            while (itr.hasMoreTokens()) {
                writer.put(itr.nextToken(), 1);
            }
        }

        @Reducer
        public int reduce(Iterable<Integer> values) {
            int sum = 0;
            for (Integer val : values) {
                sum += val;
            }
            return sum;
        }

    }

See the `PojoConfiguration` in the core tests for an example of how to
configure the POJO to run as a Hadoop `Mapper` and `Reducer`.
