### 通过调用tryIssuingAcquire方法，传入不同的业务ID，获取不同的限流令牌即可,参考一下代码实现

***

`
public class RiskServer {

    /**
     * 流量控制令牌map
     */
    private static Map<String,RateLimiter> rateLimiterMap = initRateLimiterMap();

    /***
     * @Description 初始化令牌
     * @Author lizhongwen
     * @Date 2018/6/22 10:52
     * @param  * @param
     * @return java.util.Map<java.lang.String,com.google.common.util.concurrent.RateLimiter>
     */
    private static Map<String,RateLimiter> initRateLimiterMap() {
        Map<String,RateLimiter> temp = new HashMap<String,RateLimiter>(100,0.75f);
        //领券 每秒只发出2000个令牌
        RateLimiter issuingRateLimiter = RateLimiter.create(Constants.RISK_ISSUE_COUPON_THRESHOLD);
        temp.put(Constants.RISK_ISSUE_COUPON,issuingRateLimiter);
        return temp;
    }

    /***
     * @Description 根据令桶牌标识获取不同的令牌
     * @Author lizhongwen
     * @Date 2018/6/22 10:53
     * @param  * @param biz 令桶牌标识，比如领券：Constants.RISK_ISSUE_COUPON
     * @return com.google.common.util.concurrent.RateLimiter
     */
    private static RateLimiter getRateLimiter(String biz) {
        if (rateLimiterMap == null) {
            rateLimiterMap = initRateLimiterMap();
        }
        return rateLimiterMap.get(biz);
    }

    /***
     * @Description 尝试获取领券令牌
     * @Author lizhongwen
     * @Date 2018/6/22 10:54
     * @param  * @param biz 令桶牌标识，比如领券：Constants.RISK_ISSUE_COUPON
     * @return boolean
     */
    public boolean tryIssuingAcquire(String biz){
        RateLimiter rateLimiter = getRateLimiter(biz);
        return rateLimiter.tryAcquire();
    }

}
`

