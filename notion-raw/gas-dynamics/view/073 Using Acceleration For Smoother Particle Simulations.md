<!-- notion-backup | exported 2026-12-23T06:38:51Z | id 1e53d285472681bea6cdcff054d6fb35 -->
Here is the result of "fetch" for the Page with URL https://app.notion.com/p/1e53d285472681bea6cdcff054d6fb35 as of 2026-10-22T14:35:10.246Z:
<page url="https://app.notion.com/p/1e53d285472681bea6cdcff054d6fb35" icon="notion://custom_emoji/b267c526-0f61-417a-8829-242904b6c666/22c3d285-4726-802f-925b-007a0a6fd2ac">
<ancestor-path>
<parent-data-source url="collection://28a3d285-4726-80bf-ba18-000b15096a15" name="Gas Dynamics"/>
<ancestor-2-database url="https://app.notion.com/p/28a3d2854726807287e6c4576d23b619" title=""/>
</ancestor-path>
<properties>
{"Status":"线性空间与代数结构","Tags":["Pyro Solver"],"date:开始日期:is_datetime":0,"date:日期:is_datetime":0,"url":"https://app.notion.com/p/1e53d285472681bea6cdcff054d6fb35","分类":"速度与力场","名称":"Using Acceleration For Smoother Particle Simulations","状态":"空间离散化与插值"}
</properties>
<iconMetadata>{"type":"custom_emoji","custom_emoji":{"id":"22c3d285-4726-802f-925b-007a0a6fd2ac","name":"convert_to_fire","url":"https://s3-us-west-2.amazonaws.com/public.notion-static.com/1b582327-a7ff-453c-99a3-77208e43c4a2/convert_to_fire.svg"}}</iconMetadata>
<content>
https://www.youtube.com/watch?v=ui43YK0cnXE

```c++
//sample v
vector currv = v@vel;
int maxpts = chi('maxpts');
float maxdist  = chf('maxradius');
string v_channel = chs('v_name');
float dist[] = { };
int pts[ ] = pcfind(1, 'P', v@P, maxdist, maxpts, dist);
vector pcfilter2(int input; int pts[]; 
float dist[]; string channel){    float    sum=0 , w, d;
vector    value, result = 0; float maxd = dist[-1];
int count = len(pts);
for(int i=0; i<count; ++i)  
{        value = point( input, channel, pts[i]);
w = 1 - smooth(0, maxd*1.1, dist[i]);
sum += w;        result += w * value;    } 
   result /= sum;
return result;}vector samplev = pcfilter2(1, pts, dist, v_channel);//speed
float lenv_currenv = length(currv);float lenv_samplev = length(samplev);//dir
vector dir_currv = normalize(currv);vector dir_samplev = normalize(samplev);//noise
float amp = chf('amplitude');vector fre = chv('frequence');vector offset = chv('offset') * @Frame;float rough = chf('roughness');vector noise = amp * snoise(v@P * fre + offset, 5, rough, 1);if( chi('use_noise') == 1){    dir_samplev += noise;}//weight
float w_curr = 1;
float w_samp = 0;
if(lenv_currenv < lenv_samplev){    w_samp = chf('acceleration');}else{    w_samp = chf('deceleration');}if(chi('use_direction') == 1)
    w_samp *= chf('direction_strength');//rebuild
    float speed = ((w_curr * lenv_currenv) + (w_samp * lenv_samplev)) / (w_curr + w_samp);vector dir = normalize(((w_curr * dir_currv) + (w_samp * dir_samplev)) / (w_curr + w_samp));//out
    v@vel = speed * dir * chf('vel_mult_all');
```

<p />
</content>
</page>
