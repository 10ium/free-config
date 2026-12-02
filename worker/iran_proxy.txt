import { connect } from 'cloudflare:sockets';

/**
 * IRAN PROXY COLLECTOR & HUB - 2055 CYBER EDITION (v3)
 * Author: ClashFa Team / Leo-Dream
 * Architecture: Cloudflare Worker with Edge Cache, RIPE/ipdeny IR Mining,
 *               Anti-Fake GeoIP Socket Checker & Latency-Sorted Glassmorphism UI
 */

const CACHE_TTL_SECONDS = 300; // 5 minutes edge cache

// رنج‌های فشرده رسمی IPv4 ایران (ipdeny/RIPE - 1602 بازه ادغام‌شده) برای شکار پروکسی ایران از مخازن جهانی
const IR_RANGES_PACKED = "m79q8:73,3e6m9:5m9r,13bwh:mh33,miq69:73,t98h:pa7,cn5:2db,we9:1kv,fugx:35r,babl:73,zl:73,ctfl:1ekf,6bl:6bj,4kch:1kv,u0x:1kv,5j41:1kv,23up:iyn,1kx:1kv,1dt:73,cidd:4wzj,1569t:1kv,1mgx:1ekf,70u9:mh33,94ox:e7z,dngh:1kv,19tt:1kv,j9q9:1kv,qv5:73,vhmp:sf,az29:1ekf,apkx:6bj,23up:11xb,pa9:23un,70u9:jny7,e1oh:b8jj,e1oh:pa7,3aip:sf,bup:sf,dfl:sf,oox:73,6xwc1t:pa7,5ywx:35r,1kx:sf,sh:9hb,9hc1:35r,35t:35r,35t:35r,e9kx:1kv,4qp:1kv,kxt:16n,1kx:1kv,35t:1kv,iyp:e7,jsap:1kv,1jwh:73,8em9:6bj,3979d:35r,1je9t:35r,28ld:1kv,hqf5:cn3,c7b5:1kv,d1d:73,t729:e7,2dd:e7,16p:73,2kh:1kv,4qp:e7,54x:sf,35t:1kv,1qtd:73,277l:1kv,1ftkht:1kv,cn5:sf,83l:73,1dt:73,cflt:35r,hqf5:9hb,cn5:35r,ggld:1kv,7gn5:1kv,jj7l:pa7,grnl:1kv,uy2p:pa7,mtq9:cn3,jny9:1ekf,13i9:1kv,8ow1:1ekf,7ta9:1kv,66td:pa7,npd:sf,543l:6bj,11xd:sf,8ox:35r,35s1:sf,sh:4qn,35t:35r,741:sf,1kx:73z,sh:35r,1kx:sf,6bl:sf,35t:2db,sh:sf,1c4qp:6bj,fmkh:cn3,6bl:6bj,pa81:cn3,a77l:73,75:73,75:zj,95hd:35r,qigx:2t4v,1y99tt:sf,1am9:sf,kjl:sf,2ewx:sf,5on5:sf,8ox:sf,2idq9:73,10xt:sf,21hd:sf,pa9:sf,2681:sf,hdt:sf,1g5d:sf,114x:sf,bup:sf,3if5:sf,bup:sf,35t:sf,kjl:sf,1tkx:sf,11xd:sf,3g1t:sf,741:sf,hdt:sf,1am81:sf,t8h:sf,f0h:sf,3qbl:73,qo1:1kv,2dj5:73,75:73,2681:sf,1k3l:e7,75:73,20ox:sf,pa9:sf,1hq9:sf,11xd:1kv,2kg1:sf,1qf5:sf,35t:sf,kjl:sf,3xfl:sf,2br5:sf,fsx:sf,1g5d:sf,bgh:73,78xt:sf,yrl:sf,bup:1kv,sh:2db,1mgx:sf,pa9:sf,1c75:sf,6bl:sf,8ox:sf,3gtfl:sf,10ykh:1kv,d1c1:1kv,1535:lb,40sh:6bj,35s1:6bj,6bl:6bj,2a69:35r,2wap:6bj,4e0x:cn3,cn41:pa7,1w4jl:1ekf,229t:4qn,7wh:sf,1kk5d:pa7,cn5:cn3,5sld:35r,mk8x:cn3,47pd:6bj,kd8h:1kv,22n7l:e7,dm9t:pa7,3oqp:6bj,1pmp:1kv,3c3l:73,75:73,1z5:73,5hxd:1kv,45ydj5:73,54x:e7,28j5t:pa7,1makh:35r,5cld:73,3dog1:6bj,flz5:73,mnsx:6bj,yg54x:6bj,yfytd:cn3,21qtc1:pa7,1dloh:73,3h1d:73,3g8x:cn3,53b5:35r,fsx:1kv,1kx:35r,6bl:6bj,jmyp:73,5j4sh:6bj,x6p:4qn,acxt:35r,1cyyp:73,9z41:sf,8jcx:2t4v,1qm9:e7,em9:73,2m135:73,1s01:35r,vlt:35r,pa9:35r,1ohkx:6bj,41dt:6bj,1xj5:6bj,8qzup:pa7,7dhd:e7,16p:4qn,eold:sf,17xtt:1kv,16o1:cn3,5qebl:35r,6l1d:35r,45d:73,4sn5:35r,12wx:73,mfwh:73,3i81:e7,3rsw1:1ekf,pa81:cn3,cn5:pa7,17jlt:35r,2rcx:73,ld:73,7kld:sf,1tkx:35r,3rwh:6bj,k6wx:pa7,5j41:35r,gbup:6bj,114x:sf,1bep:35r,jcx:73,1kx:e7,1on5:6bj,6bl:6bj,2a9dt:35r,188x:6bj,2s9a9:1kv,7ipdt:cn3,35fcx:cn3,6pzwh:73,vwn5:5m9r,11kox:sf,5yw3l:cn3,7j3lt:cn3,x7up:lb,ld:73,zl:e7,f0h:cn3,7q4h:cn3,4m3nl:pa7,zqip:73,zw8x:1ekf,gutd:6bj,35t:35r,88ox:e7,8ox:e7,e9:35r,1kx:e7,4ch:sf,f0h:35r,5rsx:sf,7wh:e7,16yo1:6bj,2qqdd:73,162p:1ekf,1ekh:pa7,1thq9:35r,6bl:6bj,npd:35r,9hd:1kv,fsx:35r,1e69:73,9oh:1kv,b29:35r,64h:73,6bl:35r,9hd:35r,2dd:sf,1kx:73,4jl:35r,1r7l:6bj,9wflt:1ekf,50075:e7,x6p:1kv,f6rl:4qn,11xd:6bj,41dt:6bj,5fy81:35r,3y9:73,ld:73,e9:73,389a9:sf,2q7sx:6bj,cn5:35r,gld:e7,9vl:sf,4ch:e7,d8h:73,2dd:sf,4qp:e7,em9:e7,5j5:e7,sh:e7,6pt:e7,1z5:6bj,4qp:e7,sh:e7,6bl:6bj,1kx:e7,16p:e7,4ch:e7,935:1kv,bgh:e7,sh:1kv,9hd:sf,1kx:e7,4ch:e7,2rl:73,ld:e7,e9:sf,1z5:e7,f0h:e7,5xd:35r,6bl:35r,cn5:35r,e9:e7,5xd:e7,4qp:e7,e9:35r,2rl:e7,1z5:e7,bgh:e7,7wh:2db,2dd:sf,54x:e7,1kx:sf,16p:e7,3y9:35r,4qp:e7,ao1:35r,16p:e7,fsx:35r,2dd:sf,54x:16n,35t:sf,ydd:e7,3y9:73,g75:73,e9:e7,4xt:73,2dd:e7,1z5:e7,2rl:e7,e9:e7,35t:e7,4ch:1kv,fsx:35r,1kx:35r,1kx:e7,16p:sf,2rl:e7,oht:sf,sh:6bj,35t:1kv,7wh:e7,1z5:sf,1kx:e7,1z5:e7,54x:1kv,6bl:sf,1z5:e7,6bl:1kv,sh:sf,1kx:sf,35t:e7,54x:35r,3y9:e7,6bl:e7,35t:35r,7wh:1kv,5xd:e7,sh:e7,2rl:e7,1z5:35r,qv5:e7,sh:e7,1kx:1kv,1z5:e7,5j5:1kv,16p:e7,1z5:e7,741:sf,bup:35r,sh:e7,1z5:e7,1dt:73,4ch:1kv,16p:e7,4qp:1kv,dtt:e7,dfl:e7,2rl:e7,6bl:e7,hdt:1kv,4qp:sf,jr5:35r,9hd:6bj,741:1kv,3ru2p:cn3,sg01:pa7,16ubl:1ekf,1ekh:2t4v,r1fl:cn3,cn5:cn3,1udd:35r,jhmp:cn3,ee6td:73,1s1:73,16p:1dr,75:1dr,1s1:1dr,sh:sf,sh:sf,sh:sf,sh:2rj,1z5:2db,sh:sf,sh:e7,75:73,sh:sf,df5t:e7,59mp:6bj,2zgh:6bj,13i9:1kv,xssh:pa7,im0x:35r,1fvup:6bj,1kw1:6bj,6mm9:1kv,35s1:73,1yip:73,1kht:73,3xfl:73,8ap:73,fsx:73,uf5:73,sh:73,ld:e7,1dt:73,e9:73,2dd:73,xs1:73,8su9:73,s1t:73,zl:73,iyp:73,ni9:e7,cu9:73,162p:73,75:73,10qp:73,cn5:73,45d:e7,75:73,av5:73,2yv5:73,v0h:73,b9d:73,3r5:73,gzl:73,d8h:73,zl:73,16p:73,e9:73,sh:73,3abl:73,bgh:73,1dt:73,h6p:73,269:73,8w1:73,k5d:e7,jr5:73,1z5:73,2gw1:73,rgh:73,fep:73,6ip:73,phd:73,pa9:e7,mip:e7,16p:e7,15hd:sf,sh:sf,lj5:73,ao1:73,5q9:73,7wh:73,hdt:e7,hdt:e7,cn5:e7,poh:sf,2br5:e7,3k1:73,75:73,741:73,b29:sf,v7l:e7,5xd:e7,lc1:e7,6pt:73,3y9:73,e9:73,lj5:e7,wsh:e7,e81:73,20ht:73,f7l:73,j5t:16n,e9:sf,1am9:sf,10ch:e7,9hd:e7,2dd:73,ikh:73,2x35:e7,1v5t:lb,1h4x:73,8ox:73,9hd:sf,f7l:73,e9:73,3cx:73,ld:73,jy9:sf,64h:73,3y9:73,cg1:sf,i69:e7,dtt:73,14w1:e7,1s01:73,sh:73,16p:e7,6bl:35r,13i9:sf,1z41:sf,av5:73,2dd:e7,1iip:e7,kch:73,e9:73,4hdt:35r,35t:1ekf,1svlt:1kv,sn5:lb,75:73,75:73,1535:sf,an7l:1kv,ensx:35r,21hc1:35r,35t:sf,2dd:35r,6w3l:sf,1kx:sf,4ysch:sf,1kx:sf,3n5t:sf,3pgqp:1z3,7qip:73,1tz5:73,kwzl:1ekf,41dt:35r,6bl:35r,e81:1kv,1g5d:1kv,35t:1kv,cn5:4qn,1hq9:9hb,9hd:6bj,9hd:35r,vlt:fsv,sh:1kv,jr5:cn3,m4h:35r,8lq9:cn3,2hog1:1kv,3i8sh:4qn,b29:4qn,1yd4x:cn3,11kox:35r,6bl:35r,9hd:35r,z7k1:73,hmv5:6bj,1eyo1:1kv,35t:1kv,1kw1:1kv,6l1d:27zz,l4x:1ekf,jny9:73,qo1:sf,1ai9t:1kv,2e4g1:1ekf,z475:pa7,mh35:cn3,1v7y9:73,ld:73,6pt:73,21oh:1kv,vsx:73,2rl:1kv,gq2p:35r,jke9:e7,1s1:zj,1z5:e7,e9:sf,70u9:1ekf,21d6p:73,jr5:sf,1s1:73,23u39d:73,75:73,ucqp:e7,aoe9:e7,2xudd:sf,i69:sf,1qf5:sf,jpj5:sf,1hl0xt:73,20ht:e7,75:lb,v7l:73,2k1t:35r,2wap:35r,roch:sf,t8h:2db,h6gx:e7,1jwh:6bj,iyp:6bj,j4zl:6bj,3if5:cn3,1fmdd:pa7,1hdkx:6bj,3c3l:cn3,4jk1:sf,pzi9:cn3,6bk1:6bj,iyp:e7,16p:73,ld:sf,2kh:73,75:73,3k1:73,ld:e7,ld:73,1fcx:1kv,9cld:35r,cn5:35r,12jpxd:pa7,3xwmwx:73,2joqp:35r,on37l:1kv,axhd:73,a9t:73,2fpq9:cn3,13y1oh:e7,e9:1kv,7b5:e7,75:e7,32mtq9:73,l4x:73,sh:73,1tiwx:1kv,1keebl:5m9r,2t4x:2t4v,43k01:sf,5j5:sf,8hybl:6bj,iyp:6bj,16m1oh:sf,7kutd:pa7,b29:1kv,7o2kh:73,ld:73,tla9:35r,1eqq69:73,3sgld:1kv,kjl:cn3,1z5:lb,75:73,2zbwh:1kv,cn5:pa7,1qcs8x:sf,c9m2p:pa7,1175z5:73,1eqrl:6bj,dyip:35r,8c8x:1kv,49a9:iyn,1r7l:35r,16wap:73,75:73,4kxt:4qn,2br5:6bj,45j5:73,e51d:73,1y4h:73,3pj5:sf,3uo1:e7,lc1:cn3,11xd:sf,33ep:73,k5d:73,3okch:1kv,2upt:1kv,c36kh:1kv,m4h:1kv,vlt:1kv,7wh:1kv,48em9:1ekf,z475:e7,n5z5:iyn,1gxz5:73,4tfl:cn3,20ht:73,e81:1kv,41dt:35r,mqkh:sf,bup:35r,38xt:35r,11xd:35r,bzep:1kv,53b5:1kv,x6p:cn3,1o3yf5:73,11j5:sf,1zwh:sf,e81:sf,1kx:sf,7wh:sf,2dd:sf,1kx:sf,e81:sf,1o1t:sf,agx:73,2ku9:73,7pd:73,16gx:sf,28e9:zj,we9:73,ge9:sf,35t:sf,gld:sf,qv5:sf,741:sf,2329:sf,kjl:sf,3mdd:sf,2dc1:sf,a9t:sf,ef5:73,wzl:73,169t:sf,vlt:sf,sh:sf,14ap:sf,1xj5:sf,1fcx:sf,1kx:sf,f0h:sf,3y9:sf,xz5:sf,m4h:sf,12pt:sf,cn5:e7,3ri9:sf,741:sf,dfl:sf,10ch:73,mpt:sf,1ekh:sf,tfl:73,251d:sf,2pdt:73,g75:73,e9:73,f0h:sf,3zsx:73,181t:sf,2dd:sf,16o1:sf,1c75:sf,1kx:sf,c1t:73,1eyp:sf,bup:sf,1kx:sf,1ssh:sf,cn5:sf,kjl:sf,kjl:sf,gld:sf,2zgh:sf,1kx:sf,sh:sf,d1d:73,b29:73,bup:sf,1ekh:sf,utd:sf,2ght:sf,38xt:sf,npd:1kv,1kw1:sf,5j5:sf,6bl:sf,1loh:sf,oht:e7,ydd:sf,4jl:73,f0h:sf,3bb5:sf,q9t:e7,nwh:sf,11xd:sf,12bl:73,1zb5:1kv,741:sf,gld:sf,a9t:sf,a9t:sf,27sx:sf,14ap:sf,1vy9:sf,741:sf,gld:sf,a9t:sf,xz5:sf,e81:sf,6bl:sf,lq9:73,124h:sf,agx:73,19fl:sf,sh:sf,1mgx:sf,4xt:73,1e69:sf,1czl:73,8ht:sf,6bl:sf,b29:sf,12pt:sf,ikh:e7,iyp:sf,a9t:sf,10ch:sf,6bl:sf,dfl:sf,4qp:sf,2dd:sf,jr5:sf,8ox:1kv,sh:sf,3y9:sf,cn5:1kv,1kx:sf,1kx:sf,13i9:1kv,b29:sf,e9:73,j5t:sf,cn5:sf,u0x:sf,rnl:sf,229t:sf,jr5:sf,3y9:sf,e81:sf,4ch:73,hkx:sf,3lkx:1kv,5j5:sf,1n9d:e7,1fr5:sf,fsx:e7,qgx:sf,hdt:sf,4qp:sf,1pmp:sf,pa9:sf,1czl:sf,1xj5:sf,5xd:e7,a9t:sf,1csh:73,114x:sf,1zwh:sf,7wh:sf,dmp:73,8ap:1kv,19tt:1kv,sh:sf,m4h:sf,35t:sf,bup:sf,9hd:sf,u0x:sf,sh:sf,a9t:sf,4qp:sf,a9t:1kv,1535:1kv,jr5:sf,cn5:sf,t8h:sf,1kx:sf,sh:sf,8ox:sf,m4h:1kv,6bl:sf,10qp:e7,1kx:sf,sh:sf,sh:sf,sh:sf,1kx:1kv,9hd:sf,2dd:sf,a9t:sf,t8h:1kv,hdt:sf,35t:sf,35t:sf,idd:e7,8w1:sf,a9t:sf,q2p:73,12ip:sf,rnl:sf,dfl:sf,35t:sf,kjl:1kv,35t:sf,cn5:73,9a9:sf,rnl:sf,gld:sf,cn5:sf,bup:sf,npd:sf,2dd:sf,kjl:sf,utd:sf,64h:73,7wh:sf,q2p:sf,741:sf,sh:sf,3y9:2db,sh:8ov,bup:sf,dfl:sf,14ap:sf,1bep:sf,qv5:sf,utd:sf,7wh:sf,2dd:sf,jr5:sf,17gh:6bj,3y9:sf,hdt:sf,3y9:sf,7wh:sf,1k3l:sf,bup:73,1dt:sf,5j5:sf,a9t:sf,2dd:sf,1kx:sf,x6p:sf,4qp:sf,sh:sf,9hd:sf,2dd:1kv,sh:1kv,1kx:1kv,1kx:35r,c8x:73,4xt:sf,45d:73,zy9:sf,a9t:2db,sh:sf,sh:2db,sh:1kv,sh:1kv,sh:2db,sh:1kv,we9:sf,7wh:73,h6p:sf,wld:73,54x:sf,1kx:sf,f0h:sf,kjl:sf,10ch:sf,2rl:e7,zk1:sf,oht:sf,5q9:73,75:73,741:sf,sh:sf,1kx:sf,4qp:sf,b29:sf,6bl:sf,8ox:sf,2jnl:sf,11xd:sf,9hd:sf,xz5:sf,b29:sf,1kx:sf,a9t:sf,4qp:sf,6bl:sf,7wh:sf,5j5:sf,jr5:sf,5j5:sf,5j5:sf,e81:sf,i69:sf,pa9:sf,4qp:sf,gld:sf,12pt:sf,xz5:sf,1zwh:sf,7wh:sf,e81:sf,2dd:sf,2vi9:73,xs1:sf,2329:sf,2i2p:sf,3y9:sf,191d:sf,e9:73,ef5:1kv,b29:e7,um9:73,16p:sf,d8h:73,15vl:sf,2a69:sf,19tt:sf,3y9:sf,1s1:73,xkx:sf,dfl:sf,4xt:73,gzl:sf,e81:sf,zl:73,pa9:73,8w1:sf,xz5:sf,1ds1:sf,lc1:sf,yrl:sf,5j5:sf,1kx:sf,e81:sf,gld:sf,a2p:73,b29:sf,5j5:73,269:sf,sh:sf,15vl:sf,4qp:sf,3y9:sf,251d:73,2kh:sf,2dd:sf,188x:73,18u9:sf,dfl:sf,13i9:sf,cn5:1kv,qv5:sf,sg1:sf,45d:e7,7b5:sf,16o1:73,75:73,cu9:sf,8ox:sf,fsx:sf,vlt:sf,8ox:sf,3y9:sf,1xj5:sf,e81:sf,oht:sf,m4h:sf,o3l:73,f7l:sf,9hd:sf,gld:sf,e81:sf,1o1t:sf,1loh:sf,4qp:sf,1loh:sf,2dd:sf,17gh:sf,17gh:sf,bup:sf,114x:sf,bup:sf,6bl:sf,1hq9:sf,sh:sf,1fcx:sf,u0x:sf,75:73,2kh:73,1loh:sf,10ch:sf,jr5:sf,10xt:73,vlt:sf,npd:sf,we9:sf,fsx:sf,1ssh:sf,xz5:sf,7wh:sf,1n9d:sf,utd:sf,rnl:73,75:e7,1wqp:sf,xdt:73,75:73,hdt:sf,1ybl:sf,1hq9:sf,2kh:73,1fk1:73,sg1:sf,q9t:73,75:73,sh:sf,dfl:sf,35t:sf,1ekh:sf,dfl:sf,4ch:e7,sh:sf,mip:73,sn5:sf,1g5d:sf,qv5:1kv,15vl:sf,rnl:sf,dfl:sf,u0x:sf,5c1:73,sh:sf,hdt:sf,1v5t:sf,4qp:sf,e81:sf,1kht:73,6bl:73,37cx:sf,1zwh:sf,rnl:sf,f0h:sf,8ht:73,qv5:sf,b29:sf,54x:73,14ht:73,agx:73,16v5:sf,utd:sf,iyp:sf,xdt:73,3k1:sf,2dd:sf,sh:sf,yrl:sf,1z5:e7,741:sf,12bl:e7,yrl:sf,35t:sf,4qp:sf,jy9:lb,dfl:73,21hd:73,935:sf,cn5:sf,188x:sf,3y9:sf,hdt:sf,dfl:sf,8ht:73,r9d:73,yyp:sf,12pt:73,e9:73,b29:lb,935:73,935:sf,zl:73,8ap:sf,xz5:sf,e81:sf,114x:sf,3y9:sf,8ox:sf,8ox:73,e9:73,4jl:73,hdt:sf,jr5:sf,14ap:sf,hdt:sf,1ou9:73,1y4h:sf,1ekh:sf,2iv5:sf,2xvl:73,19tt:e7,35z5:sf,14ap:sf,a9t:lb,mbl:73,2arl:sf,agx:e7,yyp:sf,16p:e7,lc1:sf,k0qv5:35r,2wao1:cn3,r0n5:73,utd:73,lc1:73,vke9:cn3,41dt:cn3,11xd:6bj,jny9:iyn,to8x:2mtb,18oox:1kv,n6dd:7wf,9hd:9hb,1kx:sf,sh:1kv,1kx:fsv,35t:35r,741:sf,6bl:e7,7i9:35r,m4h:4qn,1kx:m4f,4qp:sf,3y9:35r,35t:pa7,35t:9hb,ao1:73,4xt:a9r,8ox:1kv,1kx:6bj,1kx:9hb,e81:35r,35t:6bj,35t:35r,35t:4qn,1kx:sf,9hd:sf,f0h:sf,1kx:sf,3y9:e7,7i9:6bj,4qp:1kv,b29:sf,bup:sf,741:35r,35t:cn3,35t:sf,ibr5:pa7,ftoh:73,2yp:73,6wx:1kv,h14x:cn3,unjep:1ekf,5uwap:lb,3j281:73,3itd:73,tmp:73,9hd:73,4jl:73,1n9d:73,4q9t:73,rnl:73,ep6p:e7,75:73,3if5:73,39c1:73,75:73,2dd:73,75:73,3lkx:73,2cch:73,oht:73,1af5:73,32td:e7,3p4x:sf,dtt:73,wzl:73,n41:e7,13b5:e7,2jnl:73,fep:73,3jsx:73,7281:73,d6v5:73,75:73,8w1:73,1z5:73,c8x:73,13qbl:73,c5xd:73,75:73,1z5:73,ekg1:73,16p:73,zy9:73,8w1:73,ld:73,su9:73,fsx:73,3k1:73,11xd:73,lj5:73,ld:73,2uip:73,3s3l:lb,vk01:e7,5hc1:73,44xt:e7,bup:e7,1z41:e7,3y9:e7,7dhd:sf,2sqp:73,1qm9:6bj,fa4h:73,13b5:73,idxd:73,s1t:sf,1e69:73,e9:73,15hd:sf,aakh:73,zy9:73,3p4x:e7,fbwh:e7,8ox:73,poh:73,8ap:73,zl:e7,nb5:sf,spa9:73,8mwx:e7,8ox:73,64h:e7,jf29:73,dfl:e7,5hxd:e7,4qp:e7,e801:73,yrl:73,4um9:73,4jl:sf,16p:73,ld:73,npd:zj,1kx:73,16p:73,1s1:73,4sn5:e7,4ch:e7,ns3l:73,75:73,6bl:73,3cx:73,f7l:73,3kld:73,2yo1:73,1ybl:73,ld:lb,sg1:sf,2rl:16n,1kw1:sf,1wqp:73,xs1:sf,3g1t:sf,1535:73,zl:73,1o8x:sf,amm9:e7,1y4h:73,vsx:73,sh:73,16p:73,75:73,3nr5:e7,e9:e7,4cg1:73,4bup:e7,8ap:e7,1czl:sf,35t:sf,5c1:73,1h4x:73,4xt:73,11jwh:73,q1oh:73,3pc1:73,idd:73,4741:73,5bsx:73,3cx:73,10u0x:e7,2old:73,14ap:e7,fep:sf,1c75:73,75:73,1dt:73,2kh:sf,e9:73,83l:73,1s1:73,3d35:sf,idd:73,7xtt:73,c8x:sf,wzcx:73,12pt:e7,2rl:e7,2dd:73,19ou9:73,g7b5:1ekf,mlfl:73,5og1:73,hy4h:73,7p4x:73,1dt:73,75:73,75:73,3dvl:73,a2v5:73,3htt:73,658h:73,e9:e7,1n9d:e7,2pkx:e7,utd:e7,d7up:73,xmgx:73,n2td:73,efwh:e7,3k1:73,a9kx:1kv,1kx:35r,cn5:73,4qp:73,j11d:e7,5f5t:e7,e9:e7,x62p:73,7pd:73,49oh:73,7egx:6bj,4k5d:73,d79d:73,qtj5:73,47pd:pa7,wsh:73,bqip:73,1kx:73,sh:73,q9t:e7,3y9:e7,5j5:e7,cn41:e7,f9j5:sf,4jl:73,53wh:73,ffgh:73,1cld:73,4x6p:73,1dt:73,75:73,35t:73,5ddt:73,e81:73,7b5:73,5tz5:73,1kx:73,16p:73,8utd:e7,d5hd:73,6m0x:73,28hbep:1ekf,278irl:1kv,63up:73,e7lt:6bj,aept:73,2dd:73,75:73,dwqp:6bj,ha0x:73,1bi81:6bj,8lq9:6bj,uwox:e7,ld:73,45d:e7,75:73,h7gh:6bj,9itq9:sf,15oh:73,7wh:35r,xszl:73,1mwap:pa7,1o1t:sf,75:73,oa9t:4qn,1kx:6bj,hk3l:cn3,ye4h:sf,1kw1:6bj,v9kox:35r,9x4x:73,83l:73,ld:73,3o5d:73,50qp:35r,sg1:35r,1makh:6bj,eu4h:35r,1fhmp:73,zl:73,16gap:sf,3cw1:35r,xssh:35r,sn5:73,e9:sf,13i9:6bj,270h:35r,yku9:73,r1mp:2t4v";

let irStarts = null;
let irEnds = null;

function ensureIrRanges() {
  if (irStarts) return;
  const pairs = IR_RANGES_PACKED.split(',');
  irStarts = new Uint32Array(pairs.length);
  irEnds = new Uint32Array(pairs.length);
  let prev = 0;
  for (let i = 0; i < pairs.length; i++) {
    const sep = pairs[i].indexOf(':');
    const ds = parseInt(pairs[i].slice(0, sep), 36);
    const len = parseInt(pairs[i].slice(sep + 1), 36);
    const s = prev + ds;
    const e = s + len;
    irStarts[i] = s;
    irEnds[i] = e;
    prev = e;
  }
}

function ipToUint32(ip) {
  const p = ip.split('.');
  if (p.length !== 4) return -1;
  return (((+p[0] << 24) | (+p[1] << 16) | (+p[2] << 8) | +p[3]) >>> 0);
}

function isIpInIranDb(ip) {
  if (!isValidIP(ip)) return false;
  ensureIrRanges();
  const v = ipToUint32(ip);
  let lo = 0, hi = irStarts.length - 1, found = -1;
  while (lo <= hi) {
    const mid = (lo + hi) >>> 1;
    if (irStarts[mid] <= v) { found = mid; lo = mid + 1; }
    else hi = mid - 1;
  }
  return found >= 0 && v <= irEnds[found];
}

// لیست کامل و جامع ۲۶ منبع تجمیع پروکسی ایران (شامل منابع پویا حتی در صورت خالی بودن موقت)
const PROXY_SOURCES = [
  // منابع پیش‌فرض اصلی (حفظ شده و دست‌نخورده)
  { url: 'https://raw.githubusercontent.com/proxifly/free-proxy-list/main/proxies/countries/IR/data.txt', type: 'text' },
  { url: 'https://raw.githubusercontent.com/iplocate/free-proxy-list/main/countries/IR/proxies.txt', type: 'text' },
  { url: 'https://raw.githubusercontent.com/sunny9577/proxy-scraper/master/generated/http_proxies.json', type: 'json_sunny', protocol: 'http' },
  { url: 'https://raw.githubusercontent.com/sunny9577/proxy-scraper/master/generated/socks4_proxies.json', type: 'json_sunny', protocol: 'socks4' },
  { url: 'https://raw.githubusercontent.com/sunny9577/proxy-scraper/master/generated/socks5_proxies.json', type: 'json_sunny', protocol: 'socks5' },
  { url: 'https://raw.githubusercontent.com/themiralay/Proxy-List-World/master/data-with-geolocation.json', type: 'json_themiralay' },
  { url: 'https://raw.githubusercontent.com/vakhov/fresh-proxy-list/master/proxylist.json', type: 'json_vakhov' },

  // منابع و وب‌سرویس‌های آنلاین با تفکیک کشوری ایران
  { url: 'https://api.proxyscrape.com/v4/free-proxy-list/get?request=display_proxies&country=ir&proxy_format=protocolipport&format=text', type: 'text' },
  { url: 'https://raw.githubusercontent.com/proxyscrape/free-proxy-list/main/proxies/countries/ir/data.txt', type: 'text' },
  { url: 'https://proxylist.geonode.com/api/proxy-list?country=IR&limit=500&page=1&sort_by=lastChecked&sort_type=desc', type: 'json_geonode' },
  { url: 'https://raw.githubusercontent.com/fate0/proxylist/master/proxy.list', type: 'ndjson_fate0' },
  { url: 'https://raw.githubusercontent.com/clarketm/proxy-list/master/proxy-list.txt', type: 'text_clarketm' },

  // منابع وب تایید شده (قبلی + ۳ منبع جدید تاییدشده)
  { url: 'https://proxyspace.pro/country/ir/', type: 'html_proxyspace' },
  { url: 'https://proxycheck.app/free-proxies/ir', type: 'html_proxycheck' },
  { url: 'https://freeproxyupdate.com/iran-ir', type: 'html_freeproxyupdate' },
  { url: 'https://www.freeproxy.world/?country=IR', type: 'html_freeproxyworld' },
  { url: 'https://proxy-spider.com/proxies/locations/ir-iran-islamic-republic-of', type: 'html_proxyspider' },
  { url: 'https://litport.net/free-proxy/iran', type: 'html_litport' },
  { url: 'https://proxyhub.me/en/ir-free-proxy-list.html', type: 'html_proxyhub' },
  { url: 'https://maximilianfeix.github.io/proxy-scraper/country/ir/', type: 'html_maximilianfeix' },

  // شکار پروکسی‌های ایران از مخازن جهانی معتبر (الهام از 076one/Proxy-Finder + فیلتر رنج آی‌پی ایران)
  { url: 'https://raw.githubusercontent.com/elliottophellia/proxylist/master/results/http/global/http_checked.txt', type: 'text_global_ir', protocol: 'http' },
  { url: 'https://raw.githubusercontent.com/elliottophellia/proxylist/master/results/socks4/global/socks4_checked.txt', type: 'text_global_ir', protocol: 'socks4' },
  { url: 'https://raw.githubusercontent.com/elliottophellia/proxylist/master/results/socks5/global/socks5_checked.txt', type: 'text_global_ir', protocol: 'socks5' },
  { url: 'https://raw.githubusercontent.com/monosans/proxy-list/main/proxies/http.txt', type: 'text_global_ir', protocol: 'http' },
  { url: 'https://raw.githubusercontent.com/TheSpeedX/PROXY-List/master/socks5.txt', type: 'text_global_ir', protocol: 'socks5' },
  { url: 'https://raw.githubusercontent.com/TheSpeedX/PROXY-List/master/http.txt', type: 'text_global_ir', protocol: 'http' }
];

export default {
  async fetch(request, env, ctx) {
    if (request.method === 'OPTIONS') {
      return new Response(null, {
        headers: {
          'Access-Control-Allow-Origin': '*',
          'Access-Control-Allow-Methods': 'GET, POST, OPTIONS',
          'Access-Control-Allow-Headers': '*'
        }
      });
    }

    if (request.method !== 'GET' && request.method !== 'POST') {
      return new Response('Method Not Allowed', { status: 405 });
    }

    const url = new URL(request.url);
    const { pathname, searchParams } = url;
    const protocolFilter = (searchParams.get('protocol') || '').toLowerCase().trim();
    const formatParam = (searchParams.get('format') || '').toLowerCase().trim();
    const maxPingParam = parseInt(searchParams.get('maxPing') || '0', 10);
    const forceRefresh = searchParams.has('nocache') || searchParams.has('refresh');
    const isApiRoute = pathname.startsWith('/api/') || pathname.includes('/tested');

    if (pathname === '/favicon.ico') {
      return new Response('<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 100 100"><text y=".9em" font-size="90">⚡</text></svg>', {
        headers: { 'Content-Type': 'image/svg+xml', 'Cache-Control': 'public, max-age=86400' }
      });
    }

    // 1. بررسی حافظه کش کلودفلر برای مسیرهای خروجی عمومی
    const cache = typeof caches !== 'undefined' ? caches.default : null;
    const cacheKey = new Request(url.toString(), request);
    if (cache && !forceRefresh && !isApiRoute) {
      const cachedResponse = await cache.match(cacheKey);
      if (cachedResponse) {
        return cachedResponse;
      }
    }

    try {
      const corsHeaders = {
        'Access-Control-Allow-Origin': '*',
        'Access-Control-Allow-Methods': 'GET, POST, OPTIONS',
        'Cache-Control': isApiRoute ? 'no-cache, no-store' : `public, max-age=${CACHE_TTL_SECONDS}, s-maxage=${CACHE_TTL_SECONDS}`
      };

      // مسیر API: دریافت لیست تست‌شده‌ها با جزئیات پینگ و مرتب‌سازی
      if (pathname === '/api/tested-list') {
        const items = await getStoredTestedItems(cache);
        return new Response(JSON.stringify({
          success: true,
          count: items.length,
          proxies: items.map(i => i.proxy),
          items
        }), {
          headers: { ...corsHeaders, 'Content-Type': 'application/json; charset=utf-8' }
        });
      }

      // مسیر API: ریست و پاکسازی حافظه تست + اسنپ‌شات خام
      if (pathname === '/api/reset-tested') {
        await resetStoredTestedItems(cache, ctx);
        return new Response(JSON.stringify({
          success: true,
          message: 'حافظه پروکسی‌های تست‌شده با موفقیت پاکسازی و ریست شد.'
        }), {
          headers: { ...corsHeaders, 'Content-Type': 'application/json; charset=utf-8' }
        });
      }

      // واکشی یا بازیابی از کش اسنپ‌شات خام (برای جلوگیری از تکرار ۲۸ fetch در هر دسته تست!)
      const snapshot = await getRawSnapshot(cache, ctx, isApiRoute ? false : forceRefresh);
      const { uniqueProxies, report, sourceCounts } = snapshot;

      // مسیر API: تست دسته‌ای پروکسی‌ها با سوکت TCP و تایید غیرکلودفلری کشور ایران + ثبت پینگ
      if (pathname === '/api/test-batch') {
        const offset = Math.max(0, parseInt(searchParams.get('offset') || '0', 10));
        const limit = Math.min(Math.max(1, parseInt(searchParams.get('limit') || '10', 10)), 20);
        const batch = uniqueProxies.slice(offset, offset + limit);

        // دریافت آی‌پی فعلی ip-api.com یک‌بار برای کل دسته (جهت تست SOCKS4 بدون نیاز به DNS)
        const targetOctets = await resolveIpApiOctets(cache, ctx);

        const testPromises = batch.map(async (proxyStr) => {
          const match = proxyStr.match(/^(socks5|socks4|https|http):\/\/([^:]+):(\d+)$/);
          if (!match) return { proxy: proxyStr, ok: false, isIran: false, error: 'Invalid format' };
          const [, proto, ip, port] = match;
          const res = await testProxy(proto, ip, parseInt(port, 10), 3500, targetOctets);
          return {
            proxy: proxyStr,
            proto,
            ip,
            port: parseInt(port, 10),
            sourcesCount: sourceCounts[proxyStr] || 1,
            ...res
          };
        });

        const results = await Promise.all(testPromises);
        const aliveItemsThisBatch = results
          .filter(r => r.ok && r.isIran)
          .map(r => ({
            proxy: r.proxy,
            proto: r.proto,
            ip: r.ip,
            port: r.port,
            latencyMs: r.latencyMs || 0,
            exitIp: r.exitIp || r.ip,
            sourcesCount: r.sourcesCount || 1,
            testedAt: Date.now()
          }));

        // ادغام و مرتب‌سازی از سریع‌ترین پینگ به کندترین در کش
        let existingItems = await getStoredTestedItems(cache);
        const itemMap = new Map();
        for (const item of existingItems) itemMap.set(item.proxy, item);
        for (const item of aliveItemsThisBatch) itemMap.set(item.proxy, item);

        const mergedItems = Array.from(itemMap.values()).sort((a, b) => (a.latencyMs || 99999) - (b.latencyMs || 99999));
        if (aliveItemsThisBatch.length > 0) {
          await saveStoredTestedItems(cache, ctx, mergedItems);
        }

        const nextOffset = offset + batch.length < uniqueProxies.length ? offset + batch.length : null;

        return new Response(JSON.stringify({
          success: true,
          offset,
          batchSize: batch.length,
          totalAvailable: uniqueProxies.length,
          nextOffset,
          batchAliveCount: aliveItemsThisBatch.length,
          totalTestedAliveSoFar: mergedItems.length,
          aliveProxies: aliveItemsThisBatch.map(i => i.proxy),
          aliveItems: aliveItemsThisBatch,
          allItems: mergedItems,
          results
        }), {
          headers: { ...corsHeaders, 'Content-Type': 'application/json; charset=utf-8' }
        });
      }

      // خروجی اختصاصی ساب‌اسکریپشن ایکس‌ری برای پروکسی‌های تست‌شده سالم (مرتب‌شده بر اساس پینگ)
      if (pathname === '/xray/tested' || pathname === '/sub/tested') {
        let items = await getStoredTestedItems(cache);
        if (protocolFilter) items = items.filter(i => i.proto === protocolFilter);
        if (maxPingParam > 0) items = items.filter(i => i.latencyMs > 0 && i.latencyMs <= maxPingParam);

        let output = '';
        if (items && items.length > 0) {
          output = items.map(i => formatParam === 'hostport' ? `${i.ip}:${i.port}` : i.proxy).join('\n');
        } else {
          const fallback = uniqueProxies.slice(0, 20);
          output = `# هنوز تست زنده از طریق داشبورد وب انجام نشده یا مورد سالمی در کش نیست.\n# لطفاً داشبورد را باز کرده و دکمه تست خودکار را بزنید تا فقط پروکسی‌های تاییدشده و پرسرعت قرار گیرند.\n` +
            fallback.map(p => formatParam === 'hostport' ? p.replace(/^[a-z0-9]+:\/\//i, '') : p).join('\n');
        }

        return new Response(output, {
          headers: {
            ...corsHeaders,
            'Content-Type': 'text/plain; charset=utf-8'
          }
        });
      }

      // خروجی کلش برای پروکسی‌های تست‌شده سالم
      if (pathname === '/clash/tested') {
        let items = await getStoredTestedItems(cache);
        if (maxPingParam > 0) items = items.filter(i => i.latencyMs > 0 && i.latencyMs <= maxPingParam);
        const listToFormat = (items && items.length > 0) ? items.map(i => i.proxy) : uniqueProxies.slice(0, 20);
        return new Response(formatForClash(listToFormat), {
          headers: {
            ...corsHeaders,
            'Content-Type': 'text/yaml; charset=utf-8'
          }
        });
      }

      // اعمال فیلتر بر اساس پارامتر آدرس (Query Params)
      let filteredProxies = uniqueProxies;
      if (protocolFilter) {
        filteredProxies = uniqueProxies.filter(p => {
          const proto = (p.split('://')[0] || '').toLowerCase();
          return proto === protocolFilter;
        });
      }

      let response;

      switch (pathname) {
        case '/xray':
        case '/sub':
          response = new Response(
            filteredProxies.map(p => formatParam === 'hostport' ? p.replace(/^[a-z0-9]+:\/\//i, '') : p).join('\n'),
            { headers: { ...corsHeaders, 'Content-Type': 'text/plain; charset=utf-8' } }
          );
          break;

        case '/clash':
        case '/clash.yaml':
          response = new Response(formatForClash(filteredProxies), {
            headers: {
              ...corsHeaders,
              'Content-Type': 'text/yaml; charset=utf-8'
            }
          });
          break;

        case '/json':
          response = new Response(JSON.stringify({
            success: true,
            total: filteredProxies.length,
            protocol_filter: protocolFilter || 'all',
            summary: report.خلاصه_گزارش,
            proxies: filteredProxies.map(p => {
              const [proto, rest] = p.split('://');
              const [ip, port] = (rest || '').split(':');
              return { protocol: proto, ip, port: parseInt(port, 10), sourcesCount: sourceCounts[p] || 1, raw: p };
            })
          }, null, 2), {
            headers: {
              ...corsHeaders,
              'Content-Type': 'application/json; charset=utf-8'
            }
          });
          break;

        case '/':
          const baseUrl = `${url.protocol}//${url.host}`;
          const colo = request.cf ? (request.cf.colo || 'EDGE') : 'LOCAL';
          const visitorCountry = request.cf ? (request.cf.country || 'IR') : 'IR';
          const html = render2055Dashboard(report, uniqueProxies, sourceCounts, baseUrl, colo, visitorCountry);

          response = new Response(html, {
            headers: {
              ...corsHeaders,
              'Content-Type': 'text/html; charset=utf-8'
            }
          });
          break;

        default:
          return new Response('404 Not Found', { status: 404 });
      }

      // ذخیره پاسخ در کش کلودفلر (فقط برای مسیرهای عمومی)
      if (cache && !isApiRoute && !forceRefresh && ctx && typeof ctx.waitUntil === 'function') {
        ctx.waitUntil(cache.put(cacheKey, response.clone()));
      }

      return response;
    } catch (err) {
      console.error('Worker internal error:', err);
      return new Response('Internal Server Error: ' + err.message, { status: 500 });
    }
  }
};

// -------------------- Snapshot & Tested Cache Helpers --------------------

async function getRawSnapshot(cache, ctx, forceRefresh = false) {
  const snapKey = new Request('https://iran-proxy-collector.internal/raw_snapshot_v3');
  if (cache && !forceRefresh) {
    try {
      const cached = await cache.match(snapKey);
      if (cached) {
        return await cached.json();
      }
    } catch (_) {}
  }

  const snapshot = await fetchAndProcessProxies();
  if (cache) {
    try {
      const resp = new Response(JSON.stringify(snapshot), {
        headers: {
          'Content-Type': 'application/json',
          'Cache-Control': `public, max-age=${CACHE_TTL_SECONDS}, s-maxage=${CACHE_TTL_SECONDS}`
        }
      });
      if (ctx && typeof ctx.waitUntil === 'function') {
        ctx.waitUntil(cache.put(snapKey, resp));
      } else {
        await cache.put(snapKey, resp);
      }
    } catch (_) {}
  }
  return snapshot;
}

async function getStoredTestedItems(cache) {
  if (!cache) return [];
  try {
    const key = new Request('https://iran-proxy-collector.internal/tested_proxies_v2');
    const resp = await cache.match(key);
    if (resp) {
      const data = await resp.json();
      if (Array.isArray(data)) return data;
    }
  } catch (_) {}
  return [];
}

async function saveStoredTestedItems(cache, ctx, items) {
  if (!cache) return;
  try {
    const key = new Request('https://iran-proxy-collector.internal/tested_proxies_v2');
    const resp = new Response(JSON.stringify(items), {
      headers: {
        'Content-Type': 'application/json',
        'Cache-Control': 'public, max-age=86400, s-maxage=86400'
      }
    });
    if (ctx && typeof ctx.waitUntil === 'function') {
      ctx.waitUntil(cache.put(key, resp));
    } else {
      await cache.put(key, resp);
    }
  } catch (_) {}
}

async function resetStoredTestedItems(cache, ctx) {
  if (!cache) return;
  const keys = [
    'https://iran-proxy-collector.internal/tested_proxies_list',
    'https://iran-proxy-collector.internal/tested_proxies_v2',
    'https://iran-proxy-collector.internal/raw_snapshot_v3'
  ];
  for (const k of keys) {
    try {
      const req = new Request(k);
      if (ctx && typeof ctx.waitUntil === 'function') {
        ctx.waitUntil(cache.delete(req));
      } else {
        await cache.delete(req);
      }
    } catch (_) {}
  }
}

async function resolveIpApiOctets(cache, ctx) {
  const dohKey = new Request('https://iran-proxy-collector.internal/ip_api_a_record');
  if (cache) {
    try {
      const c = await cache.match(dohKey);
      if (c) return await c.json();
    } catch (_) {}
  }
  try {
    const r = await fetch('https://1.1.1.1/dns-query?name=ip-api.com&type=A', {
      headers: { 'Accept': 'application/dns-json' },
      signal: AbortSignal.timeout(2500)
    });
    if (r.ok) {
      const j = await r.json();
      const ans = (j.Answer || []).find(a => a.type === 1 && /^\d+\.\d+\.\d+\.\d+$/.test(a.data));
      if (ans) {
        const octets = ans.data.split('.').map(n => parseInt(n, 10));
        if (cache) {
          const resp = new Response(JSON.stringify(octets), {
            headers: { 'Content-Type': 'application/json', 'Cache-Control': 'public, max-age=3600' }
          });
          if (ctx && typeof ctx.waitUntil === 'function') ctx.waitUntil(cache.put(dohKey, resp));
          else await cache.put(dohKey, resp);
        }
        return octets;
      }
    }
  } catch (_) {}
  return [208, 95, 112, 1];
}

// -------------------- Bulletproof TCP Socket Health Checker --------------------

async function readHttpResponse(reader, maxBytes = 2048) {
  const decoder = new TextDecoder();
  let full = '';
  let totalBytes = 0;
  while (totalBytes < maxBytes) {
    const { value, done } = await reader.read();
    if (value) {
      totalBytes += value.length;
      full += decoder.decode(value, { stream: true });
      // توقف به محض دریافت هدر + خط کامل بدنه از ip-api
      const sepIdx = full.indexOf('\r\n\r\n') !== -1 ? full.indexOf('\r\n\r\n') : full.indexOf('\n\n');
      if (sepIdx !== -1) {
        const body = full.slice(sepIdx).trim();
        if (/(?:success|fail)/i.test(body) && /\d{1,3}(?:\.\d{1,3}){3}/.test(body)) {
          break;
        }
        if (body.length > 64) break;
      }
    }
    if (done) break;
  }
  return full;
}

function parseGeoApiResponse(rawText) {
  if (!rawText) return { ok: false, error: 'Empty response' };
  const sepIdx = rawText.indexOf('\r\n\r\n') !== -1 ? rawText.indexOf('\r\n\r\n') : rawText.indexOf('\n\n');
  const header = sepIdx !== -1 ? rawText.slice(0, sepIdx) : rawText;
  const body = sepIdx !== -1 ? rawText.slice(sepIdx).trim() : '';

  const statusLine = (header.split(/\r?\n/)[0] || '').trim();
  if (!statusLine.includes('200')) {
    return { ok: false, error: statusLine || 'Non-200 HTTP status' };
  }

  // انتظار قالب دقیق ip-api: success\nIR\n<IP>
  const m = body.match(/success\s+([A-Z]{2})\s+(\d{1,3}(?:\.\d{1,3}){3})/);
  if (!m) {
    return { ok: false, error: 'Blocked or invalid GeoIP body' };
  }

  const countryCode = m[1].toUpperCase();
  const exitIp = m[2];
  if (!isValidIP(exitIp)) {
    return { ok: false, error: 'Invalid exit IP' };
  }

  if (countryCode !== 'IR') {
    return { ok: false, isIran: false, countryCode, exitIp, error: `Non-IR exit (${countryCode})` };
  }

  return { ok: true, isIran: true, countryCode: 'IR', exitIp };
}

async function runSingleSocketCheck(proto, mode, ip, port, targetOctets) {
  let socket = null;
  try {
    socket = connect(`${ip}:${port}`);
    const writer = socket.writable.getWriter();
    const reader = socket.readable.getReader();
    const hostHeader = 'ip-api.com';
    const pathQuery = '/line/?fields=status,countryCode,query';

    if (mode === 'socks5') {
      await writer.write(new Uint8Array([0x05, 0x01, 0x00]));
      const { value: hResp } = await reader.read();
      if (!hResp || hResp[0] !== 0x05 || hResp[1] !== 0x00) {
        throw new Error('SOCKS5 auth failed');
      }
      await writer.write(new Uint8Array([0x05, 0x01, 0x00, 0x01, ...targetOctets, 0, 80]));
      const { value: cResp } = await reader.read();
      if (!cResp || cResp[1] !== 0x00) {
        throw new Error('SOCKS5 connect failed');
      }
      await writer.write(new TextEncoder().encode(`GET ${pathQuery} HTTP/1.1\r\nHost: ${hostHeader}\r\nUser-Agent: curl/8.4.0\r\nConnection: close\r\n\r\n`));
    } else if (mode === 'socks4') {
      await writer.write(new Uint8Array([0x04, 0x01, 0, 80, ...targetOctets, 0]));
      const { value: cResp } = await reader.read();
      if (!cResp || cResp[1] !== 0x5a) {
        throw new Error('SOCKS4 connect failed');
      }
      await writer.write(new TextEncoder().encode(`GET ${pathQuery} HTTP/1.1\r\nHost: ${hostHeader}\r\nUser-Agent: curl/8.4.0\r\nConnection: close\r\n\r\n`));
    } else if (mode === 'connect') {
      await writer.write(new TextEncoder().encode(`CONNECT ${hostHeader}:80 HTTP/1.1\r\nHost: ${hostHeader}:80\r\n\r\n`));
      const { value: cResp } = await reader.read();
      const cStr = cResp ? new TextDecoder().decode(cResp) : '';
      if (!cStr.includes('200')) {
        throw new Error('CONNECT rejected');
      }
      await writer.write(new TextEncoder().encode(`GET ${pathQuery} HTTP/1.1\r\nHost: ${hostHeader}\r\nUser-Agent: curl/8.4.0\r\nConnection: close\r\n\r\n`));
    } else {
      // plain HTTP forward proxy GET
      await writer.write(new TextEncoder().encode(`GET http://${hostHeader}${pathQuery} HTTP/1.1\r\nHost: ${hostHeader}\r\nUser-Agent: curl/8.4.0\r\nConnection: close\r\n\r\n`));
    }

    const rawText = await readHttpResponse(reader, 2048);
    try { writer.releaseLock(); } catch (_) {}
    try { reader.releaseLock(); } catch (_) {}
    try { socket.close(); } catch (_) {}

    return parseGeoApiResponse(rawText);
  } catch (err) {
    if (socket) {
      try { socket.close(); } catch (_) {}
    }
    return { ok: false, isIran: false, error: err.message };
  }
}

async function testProxy(proto, ip, port, timeoutMs = 3500, targetOctets = [208, 95, 112, 1]) {
  const startTime = Date.now();
  let timeoutId = null;

  const timeoutPromise = new Promise((_, reject) => {
    timeoutId = setTimeout(() => reject(new Error('TIMEOUT')), timeoutMs);
  });

  const testPromise = (async () => {
    if (proto.startsWith('socks5')) {
      const r = await runSingleSocketCheck(proto, 'socks5', ip, port, targetOctets);
      return { ...r, latencyMs: Date.now() - startTime };
    }
    if (proto.startsWith('socks4')) {
      const r = await runSingleSocketCheck(proto, 'socks4', ip, port, targetOctets);
      return { ...r, latencyMs: Date.now() - startTime };
    }
    // برای HTTP/HTTPS تست دوگانه روی سوکت‌های مستقل تا از خطای سوکت بسته جلوگیری شود
    const firstMode = proto === 'https' ? 'connect' : 'get';
    const secondMode = proto === 'https' ? 'get' : 'connect';
    const r1 = await runSingleSocketCheck(proto, firstMode, ip, port, targetOctets);
    if (r1.ok || (r1.countryCode && r1.countryCode !== 'IR')) {
      return { ...r1, latencyMs: Date.now() - startTime };
    }
    // فقط اگر زمان باقی مانده و خطای اول تایم‌اوت کامل نبوده، حالت دوم را روی یک سوکت جدید امتحان کن
    if (Date.now() - startTime < timeoutMs - 800 && !String(r1.error || '').includes('TIMEOUT')) {
      const r2 = await runSingleSocketCheck(proto, secondMode, ip, port, targetOctets);
      if (r2.ok) {
        return { ...r2, latencyMs: Date.now() - startTime };
      }
      return { ...r2, latencyMs: Date.now() - startTime };
    }
    return { ...r1, latencyMs: Date.now() - startTime };
  })();

  try {
    const res = await Promise.race([testPromise, timeoutPromise]);
    clearTimeout(timeoutId);
    return res;
  } catch (err) {
    clearTimeout(timeoutId);
    return { ok: false, isIran: false, latencyMs: timeoutMs, error: err.message };
  }
}

// -------------------- Source Naming, Validators & Parsers --------------------

function getFriendlySourceName(sourceUrl) {
  try {
    const url = new URL(sourceUrl);
    if (url.hostname === 'raw.githubusercontent.com') {
      const parts = url.pathname.split('/').filter(p => p);
      if (parts.length >= 3) {
        const last = parts[parts.length - 1] || '';
        if (parts[0] === 'elliottophellia' || parts[0] === 'monosans' || parts[0] === 'TheSpeedX') {
          return `${parts[0]} (${last.replace(/(_checked)?\.txt/i, '').toUpperCase()} IR-Mined)`;
        }
        return `${parts[0]}/${parts[1]}`;
      }
    }
    if (url.hostname.includes('proxyscrape.com')) {
      if (url.pathname.includes('/v4/')) return 'ProxyScrape v4 (IR)';
      if (url.pathname.includes('/v3/')) return 'ProxyScrape v3 (IR JSON)';
      const proto = url.searchParams.get('protocol') || 'all';
      return `ProxyScrape v2 (${proto.toUpperCase()})`;
    }
    if (url.hostname.includes('geonode.com')) return 'GeoNode API (Live)';
    if (url.hostname.includes('proxyspace.pro')) return 'ProxySpace (Web)';
    if (url.hostname.includes('proxycheck.app')) return 'ProxyCheck (Web)';
    if (url.hostname.includes('freeproxyupdate.com')) return 'FreeProxyUpdate (Web)';
    if (url.hostname.includes('freeproxy.world')) return 'FreeProxyWorld (Web)';
    if (url.hostname.includes('proxy-spider.com')) return 'ProxySpider (Web)';
    if (url.hostname.includes('litport.net')) return 'Litport (Web)';
    if (url.hostname.includes('proxyhub.me')) return 'ProxyHub (Web)';
    if (url.hostname.includes('maximilianfeix.github.io')) return 'ProxyScraper (GitHub Pages)';
    const parts = url.pathname.split('/').filter(p => p);
    return `${url.hostname}/${parts[parts.length - 1] || ''}`;
  } catch (e) {
    return sourceUrl;
  }
}

function isValidIP(ip) {
  if (!ip || typeof ip !== 'string') return false;
  const parts = ip.split('.');
  if (parts.length !== 4) return false;
  for (const part of parts) {
    if (!/^\d+$/.test(part)) return false;
    const n = parseInt(part, 10);
    if (n < 0 || n > 255) return false;
    if (part.length > 1 && part.startsWith('0')) return false;
  }
  const a = parseInt(parts[0], 10);
  const b = parseInt(parts[1], 10);
  const c = parseInt(parts[2], 10);
  // رد کردن آی‌پی‌های محلی، رزروشده، CGNAT و Multicast
  if (a === 0 || a === 10 || a === 127 || a >= 224) return false;
  if (a === 100 && b >= 64 && b <= 127) return false;
  if (a === 169 && b === 254) return false;
  if (a === 172 && b >= 16 && b <= 31) return false;
  if (a === 192 && b === 168) return false;
  // رد کردن آی‌پی‌های ماکت و داکیومنتی (RFC 5737)
  if (a === 192 && b === 0 && c === 2) return false;
  if (a === 198 && b === 51 && c === 100) return false;
  if (a === 203 && b === 0 && c === 113) return false;
  return true;
}

function isValidPort(port) {
  const p = parseInt(port, 10);
  return !isNaN(p) && p >= 1 && p <= 65535;
}

function cleanProxyString(proto, ip, port) {
  if (!isValidIP(ip) || !isValidPort(port)) return null;
  return `${proto.toLowerCase()}://${ip}:${port}`;
}

async function fetchAndProcessProxies() {
  const sourceReports = [];
  const promises = PROXY_SOURCES.map(source =>
    fetch(source.url, {
      headers: { 'User-Agent': 'Mozilla/5.0 (Windows NT 10.0; Win64; x64)' },
      signal: AbortSignal.timeout(8000)
    })
      .then(async response => {
        if (!response.ok) throw new Error(`Status ${response.status}`);
        if (source.type === 'json_vakhov') {
          const text = (await response.text()).trim();
          if (!text) return [];
          if (text.startsWith('[')) {
            try { return JSON.parse(text); }
            catch (e) { throw new Error('Invalid JSON array'); }
          }
          const corrected = '[' + text.replace(/}\s*{/g, '},{') + ']';
          try { return JSON.parse(corrected); }
          catch (e) { throw new Error('Invalid JSON stream'); }
        }
        if (source.type === 'ndjson_fate0' || source.type.startsWith('text') || source.type.startsWith('html_')) {
          return response.text();
        }
        return response.json();
      })
      .then(data => {
        const { proxies, stats } = parseProxies(data, source);
        const friendlyName = getFriendlySourceName(source.url);
        sourceReports.push({
          source: friendlyName,
          status: 'online',
          count: proxies.length,
          protocols: stats.protocols,
          error: null
        });
        return proxies;
      })
      .catch(error => {
        const friendlyName = getFriendlySourceName(source.url);
        sourceReports.push({
          source: friendlyName,
          status: 'offline',
          count: 0,
          protocols: {},
          error: error.message
        });
        return [];
      })
  );

  const proxyGroups = await Promise.all(promises);

  // شمارش تکرار هر پروکسی در منابع مجزا برای اولویت‌بندی هوشمند هنگام تست
  const sourceCounts = {};
  let totalFetched = 0;
  for (const group of proxyGroups) {
    totalFetched += group.length;
    const seenInGroup = new Set(group);
    for (const p of seenInGroup) {
      sourceCounts[p] = (sourceCounts[p] || 0) + 1;
    }
  }

  const allProxies = proxyGroups.flat();
  const uniqueSet = [...new Set(allProxies)];
  const duplicatesRemoved = totalFetched - uniqueSet.length;

  // مرتب‌سازی هوشمند: پروکسی‌هایی که در منابع بیشتری تکرار شده‌اند در صدر لیست قرار می‌گیرند
  const uniqueProxies = uniqueSet.sort((a, b) => (sourceCounts[b] || 1) - (sourceCounts[a] || 1));

  const protocolCounts = {};
  for (const p of uniqueProxies) {
    const proto = (p.split('://')[0] || 'other').toLowerCase();
    protocolCounts[proto] = (protocolCounts[proto] || 0) + 1;
  }

  const report = {
    خلاصه_گزارش: {
      'تعداد کل': totalFetched,
      'تکراری حذف شده': duplicatesRemoved,
      'پروکسی‌های یکتا': uniqueProxies.length,
      'پروتکل‌ها': protocolCounts
    },
    جزئیات_منابع: sourceReports,
  };

  return { uniqueProxies, report, sourceCounts };
}

function parseProxies(data, source) {
  let proxies = [];
  const protocolStats = {};
  const addProxy = (proto, ip, port) => {
    const clean = cleanProxyString(proto, ip, port);
    if (clean) {
      proxies.push(clean);
      const pr = proto.toLowerCase();
      protocolStats[pr] = (protocolStats[pr] || 0) + 1;
    }
  };

  if (source.type.startsWith('json_') && source.type !== 'json_geonode' && source.type !== 'json_proxyscrape_v3' && !Array.isArray(data)) {
    return { proxies: [], stats: { protocols: {} } };
  }

  const strData = typeof data === 'string' ? data : '';

  switch (source.type) {
    case 'text':
      strData.split('\n').forEach(line => {
        line = line.trim();
        if (!line) return;
        const match = line.match(/^([a-zA-Z0-9]+):\/\/([^:]+):(\d+)/);
        if (match) {
          addProxy(match[1], match[2], match[3]);
        } else if (line.includes(':')) {
          const [ip, port] = line.split(':');
          addProxy('http', ip, port);
        }
      });
      break;

    case 'text_simple':
      strData.split('\n').forEach(line => {
        line = line.trim();
        if (line && line.includes(':')) {
          const [ip, port] = line.split(':');
          addProxy(source.protocol, ip, port);
        }
      });
      break;

    case 'text_global_ir':
      strData.split('\n').forEach(line => {
        const m = line.trim().match(/^(\d{1,3}(?:\.\d{1,3}){3}):(\d{1,5})/);
        if (m && isIpInIranDb(m[1])) {
          addProxy(source.protocol, m[1], m[2]);
        }
      });
      break;

    case 'text_clarketm':
      strData.split('\n').forEach(line => {
        const m = line.trim().match(/^([0-9.]+):(\d+)\s+IR/);
        if (m) {
          addProxy('http', m[1], m[2]);
        }
      });
      break;

    case 'ndjson_fate0':
      strData.split('\n').forEach(line => {
        line = line.trim();
        if (!line) return;
        try {
          const item = JSON.parse(line);
          if (item && item.country === 'IR') {
            addProxy(item.type || 'http', item.host, item.port);
          }
        } catch (e) {}
      });
      break;

    case 'json_geonode':
      if (data && Array.isArray(data.data)) {
        data.data.forEach(item => {
          const proto = (item.protocols && item.protocols.length > 0 ? item.protocols[0] : 'http').toLowerCase();
          addProxy(proto, item.ip, item.port);
        });
      }
      break;

    case 'json_proxyscrape_v3':
      if (data && Array.isArray(data.proxies)) {
        data.proxies.forEach(item => {
          if (item && item.ip && item.port) {
            const p = (item.protocol || 'http').toLowerCase();
            addProxy(p, item.ip, String(item.port));
          }
        });
      }
      break;

    case 'json_sunny':
      if (Array.isArray(data)) {
        data.forEach(p => {
          if (p.country && p.country.startsWith('Iran')) {
            addProxy(source.protocol, p.ip, p.port);
          }
        });
      }
      break;

    case 'json_themiralay':
      if (Array.isArray(data)) {
        data.forEach(p => {
          if (p.geolocation && p.geolocation.countryCode === 'IR') {
            addProxy('http', p.ip, p.port);
          }
        });
      }
      break;

    case 'json_vakhov':
      if (Array.isArray(data)) {
        data.forEach(p => {
          if (p.country_code === 'IR') {
            if (p.socks5 === '1' || p.socks5 === 1) addProxy('socks5', p.ip, p.port);
            else if (p.socks4 === '1' || p.socks4 === 1) addProxy('socks4', p.ip, p.port);
            else if (p.ssl === '1' || p.ssl === 1) addProxy('https', p.ip, p.port);
            else if (p.http === '1' || p.http === 1) addProxy('http', p.ip, p.port);
          }
        });
      }
      break;

    case 'html_proxyspace':
      for (const m of strData.matchAll(/\b(\d{1,3}(?:\.\d{1,3}){3}):(\d{2,5})\b/g)) {
        addProxy('http', m[1], m[2]);
      }
      break;

    case 'html_proxycheck':
      // جداسازی بر اساس سطر جدول برای جلوگیری از تداخل بین ردیف‌ها
      for (const row of strData.matchAll(/<tr[^>]*>([\s\S]*?)<\/tr>/gi)) {
        const m = row[1].match(/(\d{1,3}(?:\.\d{1,3}){3})[\s\S]*?:(\d{2,5})[\s\S]*?\b(http|https|socks5|socks4)\b/i)
               || row[1].match(/(\d{1,3}(?:\.\d{1,3}){3})[\s\S]*?>(\d{2,5})<[\s\S]*?\b(http|https|socks5|socks4)\b/i);
        if (m) addProxy(m[3], m[1], m[2]);
      }
      break;

    case 'html_freeproxyupdate':
      for (const row of strData.matchAll(/<tr[^>]*>([\s\S]*?)<\/tr>/gi)) {
        const m = row[1].match(/<td>\s*(\d{1,3}(?:\.\d{1,3}){3})\s*<\/td>\s*<td>\s*(\d{1,5})\s*<\/td>[\s\S]*?<td>\s*<a[^>]*>\s*(https|http|socks4|socks5)/i);
        if (m) addProxy(m[3], m[1], m[2]);
      }
      break;

    case 'html_freeproxyworld':
      for (const row of strData.matchAll(/<tr[^>]*>([\s\S]*?)<\/tr>/gi)) {
        const m = row[1].match(/<td[^>]*>\s*(\d{1,3}(?:\.\d{1,3}){3})\s*<\/td>[\s\S]*?port=(\d{1,5})[\s\S]*?type=([a-zA-Z0-9]+)/i);
        if (m) addProxy(m[3], m[1], m[2]);
      }
      break;

    case 'html_proxyspider':
      for (const m of strData.matchAll(/title="(\d{1,3}(?:\.\d{1,3}){3})"[\s\S]{0,300}?title="(\d{1,5})"/g)) {
        addProxy('http', m[1], m[2]);
      }
      break;

    case 'html_litport':
      for (const row of strData.matchAll(/<tr[^>]*>([\s\S]*?)<\/tr>/gi)) {
        const m = row[1].match(/<td[^>]*>\s*(HTTP|HTTPS|SOCKS4|SOCKS5)\s*<\/td>\s*<td[^>]*>\s*(\d{1,3}(?:\.\d{1,3}){3})[\s\S]*?<\/td>\s*<td[^>]*>\s*(\d{1,5})\s*<\/td>/i);
        if (m) addProxy(m[1], m[2], m[3]);
      }
      break;

    case 'html_proxyhub':
      for (const row of strData.matchAll(/<tr[^>]*>([\s\S]*?)<\/tr>/gi)) {
        const ipM = row[1].match(/class="ip-text"[^>]*>\s*(\d{1,3}(?:\.\d{1,3}){3})\s*</i);
        const portM = row[1].match(/class="port-text"[^>]*>\s*(\d{1,5})\s*</i);
        const protoM = row[1].match(/title="(HTTP|HTTPS|SOCKS4|SOCKS5)"/i) || row[1].match(/-(http|https|socks4|socks5)-proxy-list/i);
        if (ipM && portM) addProxy(protoM ? protoM[1] : 'http', ipM[1], portM[1]);
      }
      break;

    case 'html_maximilianfeix':
      for (const row of strData.matchAll(/<tr[^>]*>([\s\S]*?)<\/tr>/gi)) {
        const m = row[1].match(/(\d{1,3}(?:\.\d{1,3}){3}):(\d{1,5})<\/a><\/td>\s*<td>\s*(HTTP|HTTPS|SOCKS4|SOCKS5)\s*<\/td>\s*<td>\s*IR\s*<\/td>/i);
        if (m) addProxy(m[3], m[1], m[2]);
      }
      break;
  }

  return { proxies, stats: { protocols: protocolStats } };
}

function formatForClash(proxies) {
  let clash = 'proxies:\n';
  let added = 0;
  for (const proxyStr of proxies) {
    const match = proxyStr.match(/^(socks5|socks4|https|http):\/\/([^:]+):(\d+)$/);
    if (!match) continue;

    let [, protocol, server, port] = match;
    let type = protocol;
    let extra = '';

    if (protocol === 'https') {
      type = 'http';
      extra += '    tls: true\n    skip-cert-verify: true\n';
    } else if (protocol === 'socks5') {
      extra += '    udp: true\n';
    }

    if (!['http', 'socks5'].includes(type)) continue;

    const name = `IR - ${protocol.toUpperCase()} - ${server}:${port}`;
    clash += `  - name: "${name}"\n`;
    clash += `    type: ${type}\n`;
    clash += `    server: ${server}\n`;
    clash += `    port: ${port}\n`;
    clash += extra;
    added++;
  }
  if (added === 0) {
    clash += '  # هیچ پروکسی سازگار با هسته کلش (HTTP / HTTPS / SOCKS5) یافت نشد؛ کلش از SOCKS4 پشتیبانی نمی‌کند.\n';
  }
  return clash;
}

// -------------------- 2055 Cyber Dashboard Renderer --------------------

function render2055Dashboard(report, proxies, sourceCounts, baseUrl, colo, country) {
  const summary = report.خلاصه_گزارش;
  const total = proxies.length;
  const pCounts = summary['پروتکل‌ها'] || {};
  const socks5Count = pCounts.socks5 || 0;
  const httpCount = pCounts.http || 0;
  const httpsCount = pCounts.https || 0;
  const socks4Count = pCounts.socks4 || 0;

  const xrayLink = `${baseUrl}/xray`;
  const clashLink = `${baseUrl}/clash`;
  const jsonLink = `${baseUrl}/json`;
  const testedXrayLink = `${baseUrl}/xray/tested`;
  const clashDeepLink = `clash://install-config?url=${encodeURIComponent(clashLink)}&name=${encodeURIComponent('Iran-Proxies')}`;

  const sourcesRows = report.جزئیات_منابع.map(s => {
    const isOnline = s.status === 'online';
    const statusBadge = isOnline
      ? '<span class="badge badge-success"><span class="pulse-dot"></span>آنلاین</span>'
      : '<span class="badge badge-danger">آفلاین</span>';
    const protos = Object.entries(s.protocols).map(([k, v]) => `${k.toUpperCase()}: ${v}`).join(' | ') || '—';
    return `<tr>
      <td class="font-mono text-cyan">${s.source}</td>
      <td>${statusBadge}</td>
      <td class="font-bold">${s.count}</td>
      <td class="text-muted text-xs font-mono">${protos}</td>
      <td class="text-xs text-muted">${s.error ? s.error : 'تأیید شده'}</td>
    </tr>`;
  }).join('');

  const jsonProxies = JSON.stringify(proxies);
  const jsonCounts = JSON.stringify(sourceCounts || {});

  return `<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>IRAN PROXY HUB | Cyber-2055</title>
  <style>
    :root {
      --bg: #070913;
      --surface: rgba(15, 23, 42, 0.7);
      --surface-border: rgba(255, 255, 255, 0.08);
      --accent-cyan: #06b6d4;
      --accent-blue: #3b82f6;
      --accent-emerald: #10b981;
      --accent-purple: #a855f7;
      --accent-rose: #f43f5e;
      --accent-amber: #f59e0b;
      --text-main: #f8fafc;
      --text-muted: #94a3b8;
    }
    * { box-sizing: border-box; margin: 0; padding: 0; }
    html, body { overflow-x: hidden; width: 100%; max-width: 100vw; position: relative; }
    body {
      background: radial-gradient(circle at 50% 0%, #172554 0%, #070913 60%, #030712 100%);
      color: var(--text-main);
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Vazirmatn", Tahoma, sans-serif;
      min-height: 100vh;
      padding: 24px 16px;
      line-height: 1.5;
    }
    .wrapper { max-width: 1100px; margin: 0 auto; width: 100%; overflow-x: hidden; }

    /* Top Telemetry Bar */
    .telemetry-bar {
      display: flex; justify-content: space-between; align-items: center;
      padding: 12px 20px; background: var(--surface); backdrop-filter: blur(20px);
      -webkit-backdrop-filter: blur(20px); border: 1px solid var(--surface-border);
      border-radius: 16px; margin-bottom: 24px; box-shadow: 0 10px 30px rgba(0,0,0,0.4); gap: 12px;
    }
    .telemetry-status { display: flex; align-items: center; gap: 10px; font-size: 13px; font-weight: 600; }
    .telemetry-badges { display: flex; gap: 8px; flex-wrap: wrap; align-items: center; }
    .pulse-dot {
      width: 10px; height: 10px; border-radius: 50%; background: var(--accent-emerald);
      box-shadow: 0 0 12px var(--accent-emerald); animation: pulse 2s infinite; flex-shrink: 0;
    }
    @keyframes pulse { 0%, 100% { opacity: 1; transform: scale(1); } 50% { opacity: 0.4; transform: scale(0.85); } }
    .edge-badge {
      font-family: monospace; font-size: 12px; background: rgba(6, 182, 212, 0.12);
      color: var(--accent-cyan); padding: 4px 10px; border-radius: 8px;
      border: 1px solid rgba(6, 182, 212, 0.3); white-space: nowrap;
    }

    /* Hero */
    .hero { text-align: center; margin: 30px 0; padding: 0 8px; }
    .hero-title {
      font-size: 2.4rem; font-weight: 900; letter-spacing: -0.5px;
      background: linear-gradient(135deg, #38bdf8 0%, #818cf8 50%, #c084fc 100%);
      -webkit-background-clip: text; -webkit-text-fill-color: transparent; margin-bottom: 8px; word-break: break-word;
    }
    .hero-desc { color: var(--text-muted); font-size: 0.95rem; word-break: break-word; }

    /* Stats Grid */
    .stats-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); gap: 16px; margin-bottom: 24px; }
    .stat-card {
      background: var(--surface); backdrop-filter: blur(16px); -webkit-backdrop-filter: blur(16px);
      border: 1px solid var(--surface-border); border-radius: 18px; padding: 20px; position: relative;
      overflow: hidden; transition: all 0.3s ease;
    }
    .stat-card:hover { transform: translateY(-3px); border-color: rgba(255, 255, 255, 0.2); }
    .stat-label { font-size: 0.85rem; color: var(--text-muted); margin-bottom: 8px; font-weight: 500; }
    .stat-value { font-size: 2rem; font-weight: 800; font-family: monospace; }
    .stat-indicator { position: absolute; top: 0; left: 0; width: 100%; height: 3px; }

    /* Panels & Links */
    .glass-panel {
      background: var(--surface); backdrop-filter: blur(20px); -webkit-backdrop-filter: blur(20px);
      border: 1px solid var(--surface-border); border-radius: 20px; padding: 24px; margin-bottom: 24px;
      box-shadow: 0 15px 35px rgba(0,0,0,0.3); overflow: hidden; width: 100%; box-sizing: border-box;
    }
    .panel-header {
      display: flex; justify-content: space-between; align-items: center; margin-bottom: 18px;
      border-bottom: 1px solid var(--surface-border); padding-bottom: 12px; gap: 8px; flex-wrap: wrap;
    }
    .panel-title { font-size: 1.15rem; font-weight: 700; color: #e2e8f0; }

    .link-group { display: flex; flex-direction: column; gap: 14px; width: 100%; }
    .link-row {
      display: flex; align-items: center; background: rgba(3, 7, 18, 0.6);
      border: 1px solid var(--surface-border); border-radius: 12px; padding: 8px 12px;
      gap: 10px; width: 100%; box-sizing: border-box;
    }
    .link-tag {
      font-size: 0.75rem; font-weight: 700; padding: 6px 12px; border-radius: 8px;
      white-space: nowrap; min-width: 90px; text-align: center; flex-shrink: 0;
    }
    .link-input {
      flex: 1; min-width: 0; width: 100%; box-sizing: border-box; background: transparent;
      border: none; color: #93c5fd; font-family: monospace; font-size: 0.85rem; direction: ltr;
      outline: none; text-overflow: ellipsis;
    }
    .link-btns-wrap { display: flex; gap: 8px; align-items: center; flex-shrink: 0; }
    .btn {
      padding: 8px 16px; border-radius: 10px; font-size: 0.85rem; font-weight: 600;
      cursor: pointer; border: none; transition: all 0.2s; white-space: nowrap;
      display: inline-flex; align-items: center; justify-content: center; gap: 6px; box-sizing: border-box;
    }
    .btn-primary { background: linear-gradient(135deg, #0284c7, #2563eb); color: white; }
    .btn-primary:hover { background: linear-gradient(135deg, #0369a1, #1d4ed8); }
    .btn-emerald { background: linear-gradient(135deg, #059669, #10b981); color: white; text-decoration: none; }
    .btn-emerald:hover { background: linear-gradient(135deg, #047857, #059669); }
    .btn-secondary { background: rgba(255, 255, 255, 0.08); color: var(--text-main); }
    .btn-secondary:hover { background: rgba(255, 255, 255, 0.15); }

    /* Live Tester Styles */
    .tester-notice-box {
      background: rgba(30, 41, 59, 0.5); border: 1px solid rgba(148, 163, 184, 0.15);
      border-right: 4px solid var(--accent-cyan); border-radius: 12px; padding: 14px 16px;
      margin-bottom: 20px; font-size: 0.88rem; line-height: 1.65; color: #cbd5e1;
    }
    .tester-notice-title { font-weight: 700; color: var(--accent-cyan); margin-bottom: 6px; display: flex; align-items: center; gap: 6px; font-size: 0.95rem; }
    .tester-notice-warning { margin-top: 8px; padding-top: 8px; border-top: 1px dashed rgba(255, 255, 255, 0.1); color: #fbbf24; font-size: 0.82rem; }
    .tester-actions-row { display: flex; gap: 10px; flex-wrap: wrap; align-items: center; margin-bottom: 18px; }
    .btn-auto-test { background: linear-gradient(135deg, #10b981, #059669); color: white; font-weight: 700; box-shadow: 0 0 15px rgba(16, 185, 129, 0.3); }
    .btn-auto-test:hover { background: linear-gradient(135deg, #059669, #047857); box-shadow: 0 0 20px rgba(16, 185, 129, 0.5); }
    .btn-auto-test.running { background: linear-gradient(135deg, #f59e0b, #d97706); animation: pulse 1.5s infinite; }
    .btn-reset { background: rgba(244, 63, 94, 0.15); color: #fb7185; border: 1px solid rgba(244, 63, 94, 0.3); }
    .btn-reset:hover { background: rgba(244, 63, 94, 0.25); }
    .progress-wrapper { margin-bottom: 18px; }
    .progress-bar-bg { width: 100%; height: 10px; background: rgba(3, 7, 18, 0.8); border-radius: 999px; overflow: hidden; border: 1px solid var(--surface-border); position: relative; }
    .progress-bar-fill { height: 100%; width: 0%; background: linear-gradient(90deg, #06b6d4, #10b981); transition: width 0.3s ease; box-shadow: 0 0 10px rgba(16, 185, 129, 0.6); }
    .progress-stats { display: flex; justify-content: space-between; margin-top: 8px; font-size: 0.8rem; color: var(--text-muted); flex-wrap: wrap; gap: 6px; }
    .tester-summary-cards { display: grid; grid-template-columns: repeat(auto-fit, minmax(130px, 1fr)); gap: 10px; margin-bottom: 16px; }
    .tester-mini-card { background: rgba(3, 7, 18, 0.5); border: 1px solid var(--surface-border); border-radius: 10px; padding: 10px 12px; text-align: center; }
    .tester-mini-label { font-size: 0.75rem; color: var(--text-muted); margin-bottom: 4px; }
    .tester-mini-value { font-family: monospace; font-size: 1.2rem; font-weight: 700; }

    /* Live Tested Results List with Ping */
    .tested-cards-list {
      max-height: 220px; overflow-y: auto; display: flex; flex-direction: column; gap: 6px;
      margin-bottom: 12px; padding-left: 2px;
    }
    .tested-item-row {
      display: flex; align-items: center; justify-content: space-between; gap: 8px;
      background: rgba(2, 6, 23, 0.75); border: 1px solid rgba(16, 185, 129, 0.2);
      border-radius: 10px; padding: 8px 12px; font-size: 0.82rem; flex-wrap: wrap;
    }
    .tested-item-addr { font-family: monospace; color: #e2e8f0; direction: ltr; cursor: pointer; font-weight: 600; }
    .tested-item-meta { display: flex; align-items: center; gap: 8px; flex-wrap: wrap; }
    .ping-badge { font-family: monospace; font-size: 0.75rem; font-weight: 700; padding: 2px 8px; border-radius: 6px; direction: ltr; }
    .ping-fast { background: rgba(16, 185, 129, 0.18); color: #34d399; border: 1px solid rgba(16, 185, 129, 0.35); }
    .ping-mid { background: rgba(245, 158, 11, 0.18); color: #fbbf24; border: 1px solid rgba(245, 158, 11, 0.35); }
    .ping-slow { background: rgba(244, 63, 94, 0.18); color: #fb7185; border: 1px solid rgba(244, 63, 94, 0.35); }
    .src-badge { font-size: 0.7rem; color: #38bdf8; background: rgba(6, 182, 212, 0.12); padding: 2px 7px; border-radius: 6px; }

    /* Interactive Filters & Terminal */
    .controls-bar { display: flex; flex-wrap: wrap; justify-content: space-between; align-items: center; gap: 12px; margin-bottom: 16px; width: 100%; }
    .tabs-group { display: flex; gap: 8px; flex-wrap: wrap; }
    .tab-btn {
      padding: 6px 14px; border-radius: 8px; font-size: 0.82rem; background: rgba(255,255,255,0.05);
      border: 1px solid var(--surface-border); color: var(--text-muted); cursor: pointer; transition: all 0.2s; white-space: nowrap;
    }
    .tab-btn.active { background: rgba(6, 182, 212, 0.15); color: var(--accent-cyan); border-color: var(--accent-cyan); font-weight: 700; }
    .search-input {
      background: rgba(3, 7, 18, 0.6); border: 1px solid var(--surface-border); border-radius: 10px;
      padding: 8px 14px; color: white; font-size: 0.85rem; direction: ltr; outline: none; width: 200px; min-width: 0; box-sizing: border-box;
    }
    .search-input:focus { border-color: var(--accent-cyan); }
    .action-btns-group { display: flex; gap: 8px; flex-wrap: wrap; }
    .terminal-box {
      width: 100%; height: 240px; background: #020617; border: 1px solid var(--surface-border);
      border-radius: 14px; padding: 14px; color: #38bdf8; font-family: monospace; font-size: 0.85rem;
      direction: ltr; resize: vertical; outline: none; box-shadow: inset 0 2px 10px rgba(0,0,0,0.6); box-sizing: border-box;
    }

    /* Table */
    .table-responsive { overflow-x: auto; -webkit-overflow-scrolling: touch; margin-top: 10px; width: 100%; border-radius: 10px; }
    table { width: 100%; min-width: 550px; border-collapse: collapse; text-align: right; }
    th { padding: 12px; background: rgba(3, 7, 18, 0.5); color: var(--text-muted); font-size: 0.8rem; border-bottom: 1px solid var(--surface-border); white-space: nowrap; }
    td { padding: 12px; border-bottom: 1px solid rgba(255, 255, 255, 0.04); font-size: 0.85rem; }
    tr:hover td { background: rgba(255, 255, 255, 0.02); }

    .badge { display: inline-flex; align-items: center; gap: 6px; padding: 4px 10px; border-radius: 20px; font-size: 0.75rem; font-weight: 600; white-space: nowrap; }
    .badge-success { background: rgba(16, 185, 129, 0.15); color: #34d399; border: 1px solid rgba(16, 185, 129, 0.3); }
    .badge-danger { background: rgba(244, 63, 94, 0.15); color: #fb7185; border: 1px solid rgba(244, 63, 94, 0.3); }
    .font-mono { font-family: monospace; }
    .font-bold { font-weight: 700; }
    .text-cyan { color: var(--accent-cyan); }
    .text-muted { color: var(--text-muted); }
    .text-xs { font-size: 0.75rem; }

    footer { text-align: center; margin-top: 40px; padding-top: 20px; color: var(--text-muted); font-size: 0.85rem; border-top: 1px solid var(--surface-border); }
    .footer-links { display: flex; justify-content: center; gap: 20px; margin-top: 10px; }
    .footer-links a { color: var(--accent-cyan); text-decoration: none; font-weight: 500; }

    #toast {
      position: fixed; bottom: 24px; left: 50%; transform: translateX(-50%) translateY(100px);
      background: #10b981; color: white; padding: 10px 24px; border-radius: 12px; font-weight: 600; font-size: 0.9rem;
      box-shadow: 0 10px 30px rgba(0,0,0,0.5); transition: transform 0.3s cubic-bezier(0.4, 0, 0.2, 1); z-index: 999;
      display: flex; align-items: center; gap: 8px;
    }
    #toast.show { transform: translateX(-50%) translateY(0); }

    @media (max-width: 768px) {
      body { padding: 14px 10px; }
      .telemetry-bar { flex-direction: column; align-items: center; text-align: center; padding: 12px 14px; gap: 10px; }
      .telemetry-badges { justify-content: center; width: 100%; }
      .edge-badge { font-size: 11px; padding: 4px 8px; }
      .hero { margin: 18px 0; }
      .hero-title { font-size: 1.5rem; }
      .hero-desc { font-size: 0.82rem; }
      .stats-grid { grid-template-columns: 1fr 1fr; gap: 10px; }
      .stat-card { padding: 14px 12px; border-radius: 14px; }
      .stat-card:first-child { grid-column: span 2; text-align: center; }
      .stat-label { font-size: 0.78rem; margin-bottom: 4px; }
      .stat-value { font-size: 1.6rem; }
      .glass-panel { padding: 16px 12px; border-radius: 16px; margin-bottom: 16px; }
      .panel-title { font-size: 1rem; }
      .link-row { flex-direction: column; align-items: stretch; padding: 10px; gap: 8px; }
      .link-tag { align-self: flex-start; font-size: 0.72rem; padding: 4px 10px; }
      .link-input { text-align: left; font-size: 0.78rem; background: rgba(0,0,0,0.35); border: 1px solid rgba(255,255,255,0.05); padding: 8px 10px; border-radius: 8px; width: 100%; min-width: 0; }
      .link-btns-wrap { width: 100%; display: flex; gap: 8px; }
      .link-btns-wrap .btn { flex: 1; padding: 8px 10px; font-size: 0.8rem; justify-content: center; }
      .tester-actions-row { flex-direction: column; align-items: stretch; }
      .tester-actions-row .btn { width: 100%; }
      .tester-summary-cards { grid-template-columns: 1fr 1fr; }
      .controls-bar { flex-direction: column; align-items: stretch; gap: 10px; }
      .tabs-group { display: flex; flex-wrap: wrap; justify-content: center; gap: 6px; width: 100%; }
      .tab-btn { padding: 6px 10px; font-size: 0.75rem; flex: 1 1 auto; text-align: center; }
      .search-input { width: 100%; font-size: 0.8rem; padding: 8px 12px; }
      .action-btns-group { display: grid; grid-template-columns: 1fr 1fr; gap: 8px; width: 100%; }
      .action-btns-group .btn-copy-filtered { grid-column: span 2; }
      .action-btns-group .btn { padding: 8px 10px; font-size: 0.78rem; justify-content: center; }
      .terminal-box { height: 200px; font-size: 0.78rem; padding: 10px; }
      footer { margin-top: 24px; font-size: 0.78rem; }
    }
    @media (max-width: 400px) {
      .hero-title { font-size: 1.35rem; }
      .stats-grid { grid-template-columns: 1fr; }
      .stat-card:first-child { grid-column: span 1; }
      .tab-btn { font-size: 0.72rem; padding: 5px 8px; }
      .action-btns-group { grid-template-columns: 1fr; }
      .action-btns-group .btn-copy-filtered { grid-column: span 1; }
    }
  </style>
</head>
<body>
  <div class="wrapper">
    <!-- Telemetry Bar -->
    <div class="telemetry-bar">
      <div class="telemetry-status">
        <span class="pulse-dot"></span>
        <span>سامانه تجمیع زنده پروکسی ایران</span>
      </div>
      <div class="telemetry-badges">
        <span class="edge-badge">کلودفلر: ${colo}</span>
        <span class="edge-badge">موقعیت: ${country}</span>
        <span class="edge-badge">کش: فعال (۵ دقیقه)</span>
      </div>
    </div>

    <!-- Hero Title -->
    <div class="hero">
      <h1 class="hero-title">مرکز پروکسی‌های آی‌پی ایران</h1>
      <p class="hero-desc">استخراج خودکار، اعتبارسنجی ضدتقلب و توزیع ابری برای کلاینت‌های V2Ray، Xray و کلش</p>
    </div>

    <!-- Stats Grid -->
    <div class="stats-grid">
      <div class="stat-card">
        <div class="stat-indicator" style="background: linear-gradient(90deg, #38bdf8, #818cf8);"></div>
        <div class="stat-label">کل پروکسی‌های فعال</div>
        <div class="stat-value text-cyan" id="totalCount">${total}</div>
      </div>
      <div class="stat-card">
        <div class="stat-indicator" style="background: #10b981;"></div>
        <div class="stat-label">پروتکل SOCKS5 (UDP)</div>
        <div class="stat-value" style="color: #34d399;">${socks5Count}</div>
      </div>
      <div class="stat-card">
        <div class="stat-indicator" style="background: #0284c7;"></div>
        <div class="stat-label">پروتکل HTTP</div>
        <div class="stat-value" style="color: #60a5fa;">${httpCount}</div>
      </div>
      <div class="stat-card">
        <div class="stat-indicator" style="background: #06b6d4;"></div>
        <div class="stat-label">پروتکل HTTPS (TLS)</div>
        <div class="stat-value" style="color: #38bdf8;">${httpsCount}</div>
      </div>
      <div class="stat-card">
        <div class="stat-indicator" style="background: #a855f7;"></div>
        <div class="stat-label">پروتکل SOCKS4</div>
        <div class="stat-value" style="color: #c084fc;">${socks4Count}</div>
      </div>
    </div>

    <!-- Subscription Hub -->
    <div class="glass-panel">
      <div class="panel-header">
        <h2 class="panel-title">⚡ لینک‌های اشتراک و ایمپورت مستقیم</h2>
      </div>
      <div class="link-group">
        <!-- Xray Link -->
        <div class="link-row">
          <span class="link-tag" style="background: rgba(56, 189, 248, 0.15); color: #38bdf8;">Xray / V2Ray</span>
          <input type="text" class="link-input" id="xrayUrl" value="${xrayLink}" readonly>
          <div class="link-btns-wrap">
            <button class="btn btn-primary" onclick="copyText('${xrayLink}')">کپی لینک</button>
          </div>
        </div>

        <!-- Clash Link -->
        <div class="link-row">
          <span class="link-tag" style="background: rgba(168, 85, 247, 0.15); color: #c084fc;">Clash Provider</span>
          <input type="text" class="link-input" id="clashUrl" value="${clashLink}" readonly>
          <div class="link-btns-wrap">
            <button class="btn btn-primary" onclick="copyText('${clashLink}')">کپی لینک</button>
            <a href="${clashDeepLink}" class="btn btn-emerald">افزودن به کلش</a>
          </div>
        </div>

        <!-- Tested Xray Link -->
        <div class="link-row" style="border-color: rgba(16, 185, 129, 0.35); background: rgba(16, 185, 129, 0.08);">
          <span class="link-tag" style="background: rgba(16, 185, 129, 0.25); color: #34d399;">⚡ تست‌شده سالم (Xray)</span>
          <input type="text" class="link-input" id="testedXrayUrl" value="${testedXrayLink}" readonly>
          <div class="link-btns-wrap">
            <button class="btn btn-emerald" onclick="copyText('${testedXrayLink}')">کپی ساب‌اسکریپشن</button>
          </div>
        </div>

        <!-- JSON Link -->
        <div class="link-row">
          <span class="link-tag" style="background: rgba(168, 85, 247, 0.15); color: #34d399;">REST API (JSON)</span>
          <input type="text" class="link-input" id="jsonUrl" value="${jsonLink}" readonly>
          <div class="link-btns-wrap">
            <button class="btn btn-primary" onclick="copyText('${jsonLink}')">کپی API</button>
          </div>
        </div>
      </div>
    </div>

    <!-- Live Health Check & Batch Tester Hub -->
    <div class="glass-panel" id="testerPanel" style="border-color: rgba(6, 182, 212, 0.3);">
      <div class="panel-header">
        <h2 class="panel-title">🔬 آزمایشگاه تست زنده، GeoIP واقعی و پینگ (Edge Checker)</h2>
        <span class="badge badge-success"><span class="pulse-dot"></span>تست TCP + تایید کشور ایران</span>
      </div>

      <!-- Explanatory Callout Notice -->
      <div class="tester-notice-box">
        <div class="tester-notice-title">
          <span>ℹ️</span> نحوه کارکرد سیستم اعتبارسنجی ضدتقلب:
        </div>
        <p>سرور ابری کلودفلر مستقیماً از طریق سوکت خام TCP به پروکسی‌ها متصل شده و ترافیک واقعی را از مسیر پروکسی به سرویس مستقل موقعیت‌یابی <code>ip-api.com</code> هدایت می‌کند. تنها در صورتی که پروکسی اتصال اینترنت واقعی را رد کند، آی‌پی خروجی آن <strong>دقیقاً متعلق به کشور ایران (IR)</strong> باشد و سرور جعلی نباشد، همراه با <strong>پینگ (ms)</strong> ذخیره و از سریع‌ترین به کندترین مرتب می‌شود.</p>
        <div class="tester-notice-warning">
          ⚠️ <strong>نکته مهم:</strong> تایید سلامت در لبه شبکه ابری به معنای واقعی بودن پروکسی است؛ اما لزوماً تضمین نمی‌کند روی همه اپراتورهای همراه یا خانگی ایران کار کند، چون ممکن است اینترنت شما پورت یا آی‌پی خاصی را محدود کرده باشد.
        </div>
      </div>

      <!-- Control Buttons -->
      <div class="tester-actions-row">
        <button id="btnAutoTest" class="btn btn-auto-test" onclick="toggleAutoTest()">
          ⚡ شروع تست خودکار هوشمند (پیوسته)
        </button>
        <button id="btnSingleBatch" class="btn btn-secondary" onclick="runSingleBatchTest()">
          تست دستی یک دسته (۱۰ تایی)
        </button>
        <button id="btnResetTest" class="btn btn-reset" onclick="resetTestState()">
          🗑️ ریست حافظه پروکسی‌ها
        </button>
      </div>

      <!-- Progress Bar -->
      <div class="progress-wrapper">
        <div class="progress-bar-bg">
          <div class="progress-bar-fill" id="progressBarFill"></div>
        </div>
        <div class="progress-stats">
          <span id="progressText">وضعیت: آماده شروع تست (پروکسی‌های چندمنبعی در اولویت اول تست می‌شوند)</span>
          <span id="progressPercent">۰٪</span>
        </div>
      </div>

      <!-- Mini Stats Row -->
      <div class="tester-summary-cards">
        <div class="tester-mini-card">
          <div class="tester-mini-label">کل پروکسی‌های مخزن</div>
          <div class="tester-mini-value text-cyan">${total}</div>
        </div>
        <div class="tester-mini-card">
          <div class="tester-mini-label">بررسی‌شده در این نشست</div>
          <div class="tester-mini-value" id="statTestedCount" style="color: #60a5fa;">۰</div>
        </div>
        <div class="tester-mini-card">
          <div class="tester-mini-label">سالم تاییدشده (ایران)</div>
          <div class="tester-mini-value" id="statAliveCount" style="color: #34d399;">۰</div>
        </div>
        <div class="tester-mini-card">
          <div class="tester-mini-label">نرخ سلامت نشست</div>
          <div class="tester-mini-value" id="statSuccessRate" style="color: #c084fc;">۰٪</div>
        </div>
      </div>

      <!-- Speed Filter Pills + Format Switch + Copy/Download -->
      <div class="controls-bar" style="margin-top: 14px; margin-bottom: 10px;">
        <div class="tabs-group">
          <button class="tab-btn tested-ping-tab active" data-ping="0" onclick="setTestedPingFilter(0)">همه سالم‌ها</button>
          <button class="tab-btn tested-ping-tab" data-ping="1000" onclick="setTestedPingFilter(1000)">🟢 زیر ۱۰۰۰ ms</button>
          <button class="tab-btn tested-ping-tab" data-ping="500" onclick="setTestedPingFilter(500)">⚡ زیر ۵۰۰ ms</button>
          <button class="tab-btn" id="btnToggleTestedFormat" onclick="toggleTestedFormat()">قالب: با پروتکل</button>
        </div>
        <div class="action-btns-group">
          <button class="btn btn-secondary" onclick="copyTestedProxies()">کپی پروکسی‌های سالم</button>
          <button class="btn btn-secondary" onclick="downloadTestedTXT()">دانلود TXT سالم‌ها</button>
        </div>
      </div>

      <span class="text-xs text-muted" id="testedListCount" style="display:block; margin-bottom: 8px;">لیست پروکسی‌های تاییدشده سالم (۰ مورد)</span>

      <!-- Latency Cards View -->
      <div id="testedCardsWrap" class="tested-cards-list"></div>

      <textarea id="testedTerminalBox" class="terminal-box" style="height: 140px; border-color: rgba(16, 185, 129, 0.2);" readonly placeholder="هنوز پروکسی سالمی ثبت نشده است. روی «شروع تست خودکار هوشمند» کلیک کنید تا پروکسی‌های سالم با پینگ و آی‌پی خروجی ایران نمایش داده شوند..."></textarea>
    </div>

    <!-- Console Terminal & Filters -->
    <div class="glass-panel">
      <div class="panel-header">
        <h2 class="panel-title">🖥️ کنسول تعاملی و فیلتر زنده پروکسی‌ها</h2>
        <span class="text-xs text-muted" id="filteredCount">نمایش: ${total} مورد</span>
      </div>

      <div class="controls-bar">
        <div class="tabs-group">
          <button class="tab-btn proto-tab active" data-proto="all" onclick="setProtocolFilter('all')">همه پروتکل‌ها</button>
          <button class="tab-btn proto-tab" data-proto="socks5" onclick="setProtocolFilter('socks5')">فقط SOCKS5</button>
          <button class="tab-btn proto-tab" data-proto="http" onclick="setProtocolFilter('http')">فقط HTTP</button>
          <button class="tab-btn proto-tab" data-proto="https" onclick="setProtocolFilter('https')">فقط HTTPS</button>
          <button class="tab-btn proto-tab" data-proto="socks4" onclick="setProtocolFilter('socks4')">فقط SOCKS4</button>
          <button class="tab-btn" id="btnToggleMainFormat" onclick="toggleMainFormat()">قالب: با پروتکل</button>
        </div>

        <input type="text" id="searchInput" class="search-input" placeholder="جستجوی پورت یا آی‌پی..." oninput="handleSearch()">

        <div class="action-btns-group">
          <button class="btn btn-secondary btn-copy-filtered" onclick="copyVisibleProxies()">کپی موارد فیلترشده</button>
          <button class="btn btn-secondary" onclick="downloadTXT()">دانلود TXT</button>
          <button class="btn btn-secondary" onclick="downloadJSON()">دانلود JSON</button>
        </div>
      </div>

      <textarea id="terminalBox" class="terminal-box" readonly></textarea>
    </div>

    <!-- Sources Telemetry Table -->
    <div class="glass-panel">
      <div class="panel-header">
        <h2 class="panel-title">📡 وضعیت لحظه‌ای ۲۶ منبع و پایگاه داده</h2>
      </div>
      <div class="table-responsive">
        <table>
          <thead>
            <tr>
              <th>نام منبع</th>
              <th>وضعیت ارتباط</th>
              <th>تعداد دریافتی</th>
              <th>تفکیک پروتکل</th>
              <th>گزارش سلامت</th>
            </tr>
          </thead>
          <tbody>
            ${sourcesRows}
          </tbody>
        </table>
      </div>
    </div>

    <footer>
      <p>طراحی شده با معماری مدرن و بهینه‌سازی ابری کلودفلر</p>
      <div class="footer-links">
        <a href="https://t.me/vpnclashfa" target="_blank">کانال تلگرام</a>
        <a href="https://x.com/coldwater_10" target="_blank">اکانت توییتر (X)</a>
      </div>
    </footer>
  </div>

  <div id="toast">✅ متن با موفقیت کپی شد!</div>

  <script>
    const ALL_PROXIES = ${jsonProxies};
    const SOURCE_COUNTS = ${jsonCounts};
    let currentFilter = 'all';
    let searchQuery = '';
    let mainWithScheme = true;

    function formatProxyStr(p, withScheme) {
      return withScheme ? p : p.replace(/^[a-z0-9]+:\\/\\//i, '');
    }

    function toggleMainFormat() {
      mainWithScheme = !mainWithScheme;
      document.getElementById('btnToggleMainFormat').textContent = mainWithScheme ? 'قالب: با پروتکل' : 'قالب: فقط IP:Port';
      document.getElementById('btnToggleMainFormat').classList.toggle('active', !mainWithScheme);
      updateTerminal();
    }

    function updateTerminal() {
      let filtered = ALL_PROXIES.filter(p => {
        const proto = (p.split('://')[0] || '').toLowerCase();
        const matchesProto = (currentFilter === 'all') || (proto === currentFilter);
        const matchesSearch = !searchQuery || p.toLowerCase().includes(searchQuery.toLowerCase());
        return matchesProto && matchesSearch;
      });

      document.getElementById('terminalBox').value = filtered.map(p => formatProxyStr(p, mainWithScheme)).join('\\n');
      document.getElementById('filteredCount').textContent = 'نمایش: ' + filtered.length + ' از ' + ALL_PROXIES.length;
    }

    function setProtocolFilter(proto) {
      currentFilter = proto;
      document.querySelectorAll('.proto-tab').forEach(btn => {
        btn.classList.toggle('active', btn.getAttribute('data-proto') === proto);
      });
      updateTerminal();
    }

    function handleSearch() {
      searchQuery = document.getElementById('searchInput').value.trim();
      updateTerminal();
    }

    function showToast(msg) {
      const toast = document.getElementById('toast');
      toast.textContent = msg || '✅ متن با موفقیت کپی شد!';
      toast.classList.add('show');
      setTimeout(() => toast.classList.remove('show'), 2200);
    }

    function copyText(text) {
      navigator.clipboard.writeText(text).then(() => showToast('✅ لینک کپی شد!'));
    }

    function copyVisibleProxies() {
      const val = document.getElementById('terminalBox').value;
      if (!val) return;
      navigator.clipboard.writeText(val).then(() => showToast('✅ لیست پروکسی‌های فیلترشده کپی شد!'));
    }

    function downloadTXT() {
      const val = document.getElementById('terminalBox').value;
      if (!val) return;
      const blob = new Blob([val], { type: 'text/plain;charset=utf-8' });
      const a = document.createElement('a');
      a.href = URL.createObjectURL(blob);
      a.download = 'iran_proxies.txt';
      a.click();
    }

    function downloadJSON() {
      const val = document.getElementById('terminalBox').value;
      if (!val) return;
      const list = val.split('\\n').filter(Boolean);
      const blob = new Blob([JSON.stringify(list, null, 2)], { type: 'application/json;charset=utf-8' });
      const a = document.createElement('a');
      a.href = URL.createObjectURL(blob);
      a.download = 'iran_proxies.json';
      a.click();
    }

    // منطق سیستم تست زنده، کش و نمایش پینگ
    let testOffset = 0;
    let isAutoTesting = false;
    let sessionCheckedCount = 0;
    let sessionAliveSet = new Set();
    let aliveTestedItems = []; // آرایه اشیاء { proxy, proto, ip, port, latencyMs, exitIp, sourcesCount }
    let testedMaxPing = 0; // 0 = همه، 1000 یا 500
    let testedWithScheme = true;
    const BATCH_SIZE = 10;

    async function loadInitialTestedList() {
      try {
        const resp = await fetch('/api/tested-list');
        if (resp.ok) {
          const data = await resp.json();
          if (data && data.success && Array.isArray(data.items) && data.items.length > 0) {
            aliveTestedItems = data.items;
            updateTestedUI();
            document.getElementById('progressText').textContent = 'حافظه قبلی لود شد (' + aliveTestedItems.length + ' پروکسی سالم مرتب بر اساس پینگ)';
          }
        }
      } catch (_) {}
    }

    function setTestedPingFilter(ms) {
      testedMaxPing = ms;
      document.querySelectorAll('.tested-ping-tab').forEach(btn => {
        btn.classList.toggle('active', parseInt(btn.getAttribute('data-ping'), 10) === ms);
      });
      updateTestedUI();
    }

    function toggleTestedFormat() {
      testedWithScheme = !testedWithScheme;
      const btn = document.getElementById('btnToggleTestedFormat');
      btn.textContent = testedWithScheme ? 'قالب: با پروتکل' : 'قالب: فقط IP:Port';
      btn.classList.toggle('active', !testedWithScheme);
      updateTestedUI();
    }

    function updateTestedUI() {
      // مرتب‌سازی از کمترین پینگ به بیشترین
      const sorted = [...aliveTestedItems].sort((a, b) => (a.latencyMs || 99999) - (b.latencyMs || 99999));
      const shown = testedMaxPing > 0
        ? sorted.filter(i => i.latencyMs > 0 && i.latencyMs <= testedMaxPing)
        : sorted;

      const box = document.getElementById('testedTerminalBox');
      box.value = shown.map(i => formatProxyStr(i.proxy, testedWithScheme)).join('\\n');

      // رندر کارت‌های پینگ‌دار
      const cardsWrap = document.getElementById('testedCardsWrap');
      cardsWrap.innerHTML = '';
      shown.forEach(item => {
        const row = document.createElement('div');
        row.className = 'tested-item-row';

        const addrSpan = document.createElement('span');
        addrSpan.className = 'tested-item-addr';
        const formattedAddr = formatProxyStr(item.proxy, testedWithScheme);
        addrSpan.textContent = formattedAddr;
        addrSpan.title = 'کلیک برای کپی';
        addrSpan.onclick = () => copyText(formattedAddr);

        const meta = document.createElement('div');
        meta.className = 'tested-item-meta';

        const sc = item.sourcesCount || SOURCE_COUNTS[item.proxy] || 1;
        if (sc > 1) {
          const srcSpan = document.createElement('span');
          srcSpan.className = 'src-badge';
          srcSpan.textContent = sc + ' منبع';
          meta.appendChild(srcSpan);
        }

        const pingSpan = document.createElement('span');
        const ms = item.latencyMs || 0;
        pingSpan.className = 'ping-badge ' + (ms < 1000 ? 'ping-fast' : (ms <= 2000 ? 'ping-mid' : 'ping-slow'));
        pingSpan.textContent = ms > 0 ? ms + ' ms' : 'OK';
        meta.appendChild(pingSpan);

        row.appendChild(addrSpan);
        row.appendChild(meta);
        cardsWrap.appendChild(row);
      });

      document.getElementById('statAliveCount').textContent = aliveTestedItems.length;
      document.getElementById('statTestedCount').textContent = sessionCheckedCount;
      document.getElementById('testedListCount').textContent = 'لیست پروکسی‌های تاییدشده سالم: ' + shown.length + ' مورد' + (testedMaxPing > 0 ? ' (زیر ' + testedMaxPing + ' ms از کل ' + aliveTestedItems.length + ')' : '');

      const percent = ALL_PROXIES.length > 0 ? Math.min(100, Math.round((testOffset / ALL_PROXIES.length) * 100)) : 0;
      document.getElementById('progressBarFill').style.width = percent + '%';
      document.getElementById('progressPercent').textContent = percent + '٪';

      // محاسبه دقیق نرخ سلامت بدون امکان عبور از ۱۰۰٪ بعد از رفرش صفحه
      const rate = sessionCheckedCount > 0 ? Math.min(100, Math.round((sessionAliveSet.size / sessionCheckedCount) * 100)) : 0;
      document.getElementById('statSuccessRate').textContent = rate + '٪';
    }

    async function runSingleBatchTest() {
      if (testOffset >= ALL_PROXIES.length) {
        showToast('ℹ️ تمام پروکسی‌های مخزن بررسی شده‌اند!');
        document.getElementById('progressText').textContent = 'پایان تست: تمام پروکسی‌ها بررسی شدند.';
        return false;
      }

      const btnBatch = document.getElementById('btnSingleBatch');
      btnBatch.disabled = true;
      btnBatch.textContent = 'در حال تست...';

      const currentBatchStart = testOffset;
      document.getElementById('progressText').textContent = 'در حال تست دسته ' + (Math.floor(testOffset / BATCH_SIZE) + 1) + ' (پروکسی‌های ' + (currentBatchStart + 1) + ' تا ' + Math.min(testOffset + BATCH_SIZE, ALL_PROXIES.length) + ')...';

      try {
        const resp = await fetch('/api/test-batch?offset=' + testOffset + '&limit=' + BATCH_SIZE);
        const data = await resp.json();

        if (data && data.success) {
          sessionCheckedCount += data.batchSize;

          const newItems = Array.isArray(data.aliveItems) ? data.aliveItems : [];
          newItems.forEach(item => {
            sessionAliveSet.add(item.proxy);
            const idx = aliveTestedItems.findIndex(x => x.proxy === item.proxy);
            if (idx >= 0) aliveTestedItems[idx] = item;
            else aliveTestedItems.push(item);
          });

          if (data.nextOffset !== null && data.nextOffset !== undefined) {
            testOffset = data.nextOffset;
          } else {
            testOffset = ALL_PROXIES.length;
          }

          updateTestedUI();
          document.getElementById('progressText').textContent = 'دسته تکمیل شد. یافته سالم ایران: ' + data.batchAliveCount + ' مورد.';
          btnBatch.disabled = false;
          btnBatch.textContent = 'تست دستی یک دسته (۱۰ تایی)';
          return testOffset < ALL_PROXIES.length;
        } else {
          throw new Error('خطا در پاسخ سرور');
        }
      } catch (err) {
        document.getElementById('progressText').textContent = 'خطا در اجرای تست: ' + err.message;
        btnBatch.disabled = false;
        btnBatch.textContent = 'تست دستی یک دسته (۱۰ تایی)';
        return false;
      }
    }

    async function toggleAutoTest() {
      const btn = document.getElementById('btnAutoTest');
      if (isAutoTesting) {
        isAutoTesting = false;
        btn.classList.remove('running');
        btn.textContent = '⚡ ادامه تست خودکار هوشمند (پیوسته)';
        document.getElementById('progressText').textContent = 'تست خودکار متوقف شد.';
        return;
      }

      isAutoTesting = true;
      btn.classList.add('running');
      btn.textContent = '⏸️ توقف تست خودکار';

      while (isAutoTesting && testOffset < ALL_PROXIES.length) {
        const hasMore = await runSingleBatchTest();
        if (!hasMore || !isAutoTesting) break;
        await new Promise(r => setTimeout(r, 250));
      }

      isAutoTesting = false;
      btn.classList.remove('running');
      if (testOffset >= ALL_PROXIES.length) {
        btn.textContent = '✅ تست کامل به پایان رسید';
        document.getElementById('progressText').textContent = '🎉 تمام پروکسی‌ها با موفقیت آزمایش شدند.';
        showToast('🎉 فرایند تست ۱۰۰٪ با موفقیت پایان یافت!');
      } else {
        btn.textContent = '⚡ ادامه تست خودکار هوشمند (پیوسته)';
      }
    }

    async function resetTestState() {
      if (!confirm('آیا از ریست کردن حافظه پروکسی‌های تست‌شده مطمئن هستید؟')) return;
      try {
        await fetch('/api/reset-tested');
      } catch (_) {}
      isAutoTesting = false;
      testOffset = 0;
      sessionCheckedCount = 0;
      sessionAliveSet = new Set();
      aliveTestedItems = [];
      const btn = document.getElementById('btnAutoTest');
      btn.classList.remove('running');
      btn.textContent = '⚡ شروع تست خودکار هوشمند (پیوسته)';
      updateTestedUI();
      document.getElementById('testedTerminalBox').value = '';
      document.getElementById('progressText').textContent = 'حافظه پروکسی‌های تست‌شده ریست شد.';
      showToast('🗑️ حافظه پروکسی‌های تست‌شده با موفقیت پاک شد!');
    }

    function copyTestedProxies() {
      const val = document.getElementById('testedTerminalBox').value;
      if (!val) {
        showToast('⚠️ لیست پروکسی‌های سالم هنوز خالی است!');
        return;
      }
      navigator.clipboard.writeText(val).then(() => showToast('✅ لیست پروکسی‌های سالم کپی شد!'));
    }

    function downloadTestedTXT() {
      const val = document.getElementById('testedTerminalBox').value;
      if (!val) {
        showToast('⚠️ لیست پروکسی‌های سالم هنوز خالی است!');
        return;
      }
      const blob = new Blob([val], { type: 'text/plain;charset=utf-8' });
      const a = document.createElement('a');
      a.href = URL.createObjectURL(blob);
      a.download = 'iran_tested_alive_proxies.txt';
      a.click();
    }

    // مقداردهی اولیه
    updateTerminal();
    loadInitialTestedList();
  </script>
</body>
</html>`;
}
