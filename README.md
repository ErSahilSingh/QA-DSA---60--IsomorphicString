# QA-DSA---60--IsomorphicString

var isIsomorphic = function(s, t) {
    let mapSofT={}
    let mapTofS={}
    for(let i=0;i<s.length;i++){
        if(!mapSofT[s[i]] && !mapTofS[t[i]]){
           mapSofT[s[i]]=t[i] 
           mapTofS[t[i]]=s[i] 
        } else if(mapTofS[t[i]] !== s[i]){
            return false
        }else if(mapSofT[s[i]] !== t[i]){
            return false
        }
    }
    return true
    
};
