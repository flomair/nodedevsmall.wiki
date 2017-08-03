Welcome to the nodedevsmall wiki!

Markdown | Less | Pretty
-------- | ---- | ------
*Still* | `renders` | **nicely**
1 | 2 | 3
    const setAdapter = async(config, current, timeout) => {
    const adapter = await manageTcpWrap('set_adapter_hex', current,config, timeout);
    if (!adapter.response.ip)
        throw {error: CONSTS.errors.ADD_SURFACE_SET_ADAPTER, params: [adapter.response.adapter]};
    return adapter.response.ip
};
