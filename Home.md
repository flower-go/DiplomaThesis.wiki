Výsledky:
bez berta, s label smoothingem
* _'morpho_tagger_2.py-2020-07-09_154522-bs=64,b=None,b2=0.99,cd=0,cd=256,d=pdt-3.5,dm=False,d=0.5,e=None,e=forms.vectors-w5-d300-ns5.npz,e=40:1e-3,20:1e-4,fl=1,f=Tags,Lemmas,ls=0.03,lrm=2,meb=300,rc=LSTM,rcd=512,rl=3,wd=512,wd=0.2'_.   
**Test, epoch 20, lr 0.0001, loss: 8.47, TagsRaw: 97.18, TagsDict: 97.38, LemmasRaw: 98.55, LemmasDict: 98.81**

bertí embeddingy
* 'morpho_tagger_2.py-2020-07-16_105310-bs=64,b=bert-base-multilingual-uncased,b2=0.99,cd=0,cd=256,d=pdt-3.5,dm=False,d=0.5,e=None,e=forms.vectors-w5-d300-ns5.npz,e=40:1e-3,20:1e-4,fl=1,f=Tags,Lemmas,ls=0.03,lrm=2,meb=300,rc=LSTM,rcd=512,rl=3,wd=512,wd=0.2'.  
**Test, epoch 20, lr 0.0001, loss: 6.62, TagsRaw: 97.81, TagsDict: 97.94, LemmasRaw: 98.69, LemmasDict: 98.93**

s bertem trénovaným
**Test, epoch 1, lr 1e-06, loss: 12.82, TagsRaw: 97.85, TagsDict: 97.99, LemmasRaw: 98.69, LemmasDict: 98.94**
